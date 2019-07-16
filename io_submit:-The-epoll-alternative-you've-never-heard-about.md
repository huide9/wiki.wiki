[原文](https://blog.cloudflare.com/io_submit-the-epoll-alternative-youve-never-heard-about/)

My curiosity was piqued by an LWN article about IOCB_CMD_POLL - A new kernel polling interface. It discusses an addition of a new polling mechanism to Linux AIO API, which was merged in 4.18 kernel. The whole idea is rather intriguing. The author of the patch is proposing to use the Linux AIO API with things like network sockets.

Hold on. The Linux AIO is designed for, well, Asynchronous disk IO! Disk files are not the same thing as network sockets! Is it even possible to use the Linux AIO API with network sockets in the first place?

The answer turns out to be a strong YES! In this article I'll explain how to use the strengths of Linux AIO API to write better and faster network servers.

But before we start, what is Linux AIO anyway?
[[https://blog.cloudflare.com/content/images/2019/01/6891085910_3390ebe29f_k.jpg]]

#Introduction to Linux AIO
Linux AIO exposes asynchronous disk IO to userspace software.

Historically on Linux, all disk operations were blocking. Whether you did `open()`, `read()`, `write()` or `fsync()`, you could be sure your thread would **stall** if the needed data and meta-data was not ready in disk cache. **_This usually isn't a problem. If you do small amount of IO or have plenty of memory, the disk syscalls would gradually fill the cache and on average be rather fast._**

The IO operation performance drops for IO-heavy workloads, like databases or caching web proxies. In such applications it would be tragic if a whole server stalled, just because some odd read() syscall had to wait for disk.

To work around this problem, applications use one of the three approaches:

1. Use **thread pools** and **offload blocking syscalls to worker threads**. This is what `glibc POSIX AIO` (not to be confused with Linux AIO) wrapper does. (See: [IBM's documentation](https://www.ibm.com/developerworks/linux/library/l-async/)). This is also what we ended up doing in our application at Cloudflare - [we offloaded read() and open() calls to a thread pool](https://blog.cloudflare.com/how-we-scaled-nginx-and-saved-the-world-54-years-every-day/).

2. Pre-warm the disk cache with posix_fadvise(2) and hope for the best.

3. Use Linux AIO with XFS filesystem, [file opened with O_DIRECT](https://lwn.net/Articles/671649/), and [avoid the undocumented pitfalls](https://www.scylladb.com/2016/02/09/qualifying-filesystems/).

None of these methods is perfect. Even the Linux AIO if used carelessly, could still block in the io_submit() call. This was recently mentioned in [another LWN article](https://lwn.net/Articles/724198/):

>The Linux asynchronous I/O (AIO) layer tends to have many critics and few defenders, but most people at least >expect it to actually be asynchronous. In truth, an AIO operation can block in the kernel for a number of >reasons, making AIO difficult to use in situations where the calling thread truly cannot afford to block.

Now that we know what Linux AIO API doesn't do well, let's see where it shines.

#Simplest Linux AIO program
To use Linux AIO you first need [to define the 5 needed syscalls](https://github.com/cloudflare/cloudflare-blog/blob/master/2019-01-io-submit/aio_passwd.c) - glibc doesn't provide wrapper functions. To use Linux AIO we need:

1. First call `io_setup()` to setup the `aio_context` data structure. Kernel will hand us an opaque pointer.
2. Then we can call `io_submit()` to submit a vector of "I/O control blocks" `struct iocb` for processing.
3. Finally, we can call `io_getevents()` to block and wait for a vector of `struct io_event` - completion notification of the iocb's.

There are 8 commands that can be submitted in an iocb. Two read, two write, two fsync variants and a POLL command introduced in 4.18 Kernel:
```
IOCB_CMD_PREAD = 0,
IOCB_CMD_PWRITE = 1,
IOCB_CMD_FSYNC = 2,
IOCB_CMD_FDSYNC = 3,
IOCB_CMD_POLL = 5,   /* from 4.18 */
IOCB_CMD_NOOP = 6,
IOCB_CMD_PREADV = 7,
IOCB_CMD_PWRITEV = 8,
```
The `struct iocb` passed to `io_submit` is large, and tuned for disk IO. Here's a simplified version:
```
struct iocb {
  __u64 data;           /* user data */
  ...
  __u16 aio_lio_opcode; /* see IOCB_CMD_ above */
  ...
  __u32 aio_fildes;     /* file descriptor */
  __u64 aio_buf;        /* pointer to buffer */
  __u64 aio_nbytes;     /* buffer size */
...
}
```
The completion notification retrieved from `io_getevents`:
```
struct io_event {
  __u64  data;  /* user data */
  __u64  obj;   /* pointer to request iocb */
  __s64  res;   /* result code for this event */
  __s64  res2;  /* secondary result */
};
```
Let's try an example. Here's the simplest program reading /etc/passwd file with Linux AIO API:
```
fd = open("/etc/passwd", O_RDONLY);

aio_context_t ctx = 0;
r = io_setup(128, &ctx);

char buf[4096];
struct iocb cb = {.aio_fildes = fd,
                  .aio_lio_opcode = IOCB_CMD_PREAD,
                  .aio_buf = (uint64_t)buf,
                  .aio_nbytes = sizeof(buf)};
struct iocb *list_of_iocb[1] = {&cb};

r = io_submit(ctx, 1, list_of_iocb);

struct io_event events[1] = {{0}};
r = io_getevents(ctx, 1, 1, events, NULL);

bytes_read = events[0].res;
printf("read %lld bytes from /etc/passwd\n", bytes_read);
```
Full source is, as usual, on [github](https://github.com/cloudflare/cloudflare-blog/blob/master/2019-01-io-submit/aio_passwd.c). Here's an strace of this program:
```
openat(AT_FDCWD, "/etc/passwd", O_RDONLY)
io_setup(128, [0x7f4fd60ea000])
io_submit(0x7f4fd60ea000, 1, [{aio_lio_opcode=IOCB_CMD_PREAD, aio_fildes=3, aio_buf=0x7ffc5ff703d0, aio_nbytes=4096, aio_offset=0}])
io_getevents(0x7f4fd60ea000, 1, 1, [{data=0, obj=0x7ffc5ff70390, res=2494, res2=0}], NULL)
```
This all worked fine! But the disk read was not asynchronous: the `io_submit` syscall blocked and did all the work! The `io_getevents` call finished instantly. We could try to make the disk read async, but this requires `O_DIRECT` flag which skips the caches.

Lets try to better illustrate the blocking nature of `io_submit` on normal files. Here's similar example, showing strace when reading large 1GiB block from `/dev/zero`:
```
io_submit(0x7fe1e800a000, 1, [{aio_lio_opcode=IOCB_CMD_PREAD, aio_fildes=3, aio_buf=0x7fe1a79f4000, aio_nbytes=1073741824, aio_offset=0}]) \
    = 1 <0.738380>
io_getevents(0x7fe1e800a000, 1, 1, [{data=0, obj=0x7fffb9588910, res=1073741824, res2=0}], NULL) \
    = 1 <0.000015>
```
The kernel spent 738ms in `io_submit` and only 15us in `io_getevents`. The kernel behaves the same way with network sockets - all the work is done in `io_submit`.
[[https://blog.cloudflare.com/content/images/2019/01/Network_card-2.jpg]]

# Linux AIO with sockets - batching
