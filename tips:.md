[installation](installation)
- [google key](google-key)
- [steps](steps)
  - [install k8s](install-k8s)

# installation
## steps
### install k8s
#### 1. get google REPO key for installation packages (ubuntu)
```
apt-get update
apt-get install -y apt-transport-https
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apg-key add  -
```
alternation if hit gpg issue
```
    wget --no-check-certificate https://packages.cloud.google.com/apt/doc/apt-key.gpg
    apg-get add apt-key.pgp
```
#### 2. update package source list 
```
cat <<EOF >/etc/apt/source.list.d/kubernetes.list
deb http://apt.kubernetes.io/  kubernetes-xenial main
EOF

$apt-get update 
```
#### 3. install packages
```$apt-get install docker.io kubeadm kubectl kubelet kubernetes-cni```

#### 4. initiate kubernates
```kubeadm init```

####  5. notes:
##### switch off swap
```
?? https://github.com/kubernetes/kubeadm/issues/610
#sudo swapoff -a
```
#### 6. setup network (on the same master node)

weave-net as a example: 
```
# for pod network setting  `kube-dns-xxx-xxx` shown by `kubectl -n kube-system get pods`
$ kubectl apply --filename https://git.io/weave-kube-1.6
replaced by:
$ kubectl apply -f "https://cloud.weave.works/k8s/net?k8s-version=$(kubectl version | base64 | tr -d '\n')"
```
#### 7. join worker node
```
sudo swapoff -a && \
sudo kubeadm join 10.137.35.13:6443 --token 4iglv2.whbznq9qtro6r7yd \
    --discovery-token-ca-cert-hash sha256:d05eb6dd2b8c77bb6413f5a9b3f722ae5ce5f9a987338d26c4f4cf06fe11267b
```
##### notes
**you need copy admin.conf to every minion manually to enable `kubectl`**
```
scp root@dke-ubu16-101:/etc/kubernetes/admin.conf ~/.kube/config && chown 1000:1000 ~/.kube/config
```
