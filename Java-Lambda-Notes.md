##### Table of Contents  
[Java 8中有效的Lambda表达式](#Java-8中有效的Lambda表达式) <br>
[函数式接口](#函数式接口)<br>
[函数描述符](#函数描述符)<br>
[Java 8中的常用函数式接口](#Java-8中的常用函数式接口)<br>
 - [异常 Lambda 还有函数式接口](#异常-Lambda-还有函数式接口)<br>
 - [类型检查](#类型检查)<br>
   - [同样的Lambda 不同的函数式接口](#同样的Lambda-不同的函数式接口)<br>
 - [菱形运算符](#菱形运算符)<br>
 - [特殊的void兼容规则](#特殊的void兼容规则)<br>
 - [类型推断](#类型推断)<br>
 - [使用局部变量](#使用局部变量)<br>
   - [对局部变量的限制](#对局部变量的限制)<br>
 - [闭包](#闭包)<br>
[方法引用](#方法引用)<br>
 - [方法引用介绍](#方法引用介绍)<br>
 - [Lambda及其等效方法引用的例子:](#Lambda及其等效方法引用的例子:)<br>
   - [如何构建方法引用](#如何构建方法引用) <br>
 - [构造函数引用](#构造函数引用)<br>
   - [实例-创建一个含三个参数的构造函数的函数式接口并引用](#实例-创建一个含三个参数的构造函数的函数式接口并引用)<br>

[Lambda 和方法引用实例](#Lambda-和方法引用实例)<br>
[Useful methods to compose lambda expressions](#Useful-methods-to-compose-lambda-expressions)<br>
 - [比较器复合 Composing Comparators](#Composing-Comparators)
 - [谓词复合 Composing Predicates](#Composing-Predicates)
   - [实例](#实例)
 - [函数复合 Composing Functions](#Composing-Functions)
[Java8 Lambdas](#Java8-Lambdas)

## Java 8中有效的Lambda表达式
|序号|表达式 | 说明 |
|----|----|----|
|1 |(String s) -> s.length()|第一个Lambda表达式具有一个String类型的参数并返回一个int。 Lambda没有return语句，因为已经隐含了return|
|2| (Apple a) -> a.getWeight() > 150| 第二个Lambda表达式有一个Apple 类 型 的参数并返回一个boolean （苹果的重量是否超过150克）|
|3|(int x, int y) -> {<br>   System.out.println("Result: ");<br>   System.out.println(x + y);<br>}| 第三个Lambda表达式具有两个int类型的参数而没有返回值（ void返回）。注意Lambda表达式可以包含多行语句，这里是两行 |
|4|()->42| 第四个Lambda表达式没有参数，返回一个int |
|5|(Apple a1, Apple a2) -> a1.getWeight().compareTo(a2.getWeight()) | 第五个Lambda表达式具有两个Apple类型的参数，返回一个int：比较两个Apple的重量 |

Java语言设计者选择这样的语法，是因为C#和Scala等语言中的类似功能广受欢迎。 

Lambda的基本语法是:```  (parameters) -> expression```
<br>或（请注意语句的花括号）
```    (parameters) -> { statements; } ```

**Lambda仅可用于上下文是函数式接口的情况.**

## 函数式接口
就是只定义一个抽象方法的接口

**Java API中的一些函数式接口:**
```
public interface Predicate<T>{
   boolean test (T t);
}

public interface Comparator<T> {
  int compare(T o1, T o2);
}
public interface Runnable{
  void run();
}
public interface ActionListener extends EventListener{
  void actionPerformed(ActionEvent e);
}
public interface Callable<V>{
  V call();
}
public interface PrivilegedAction<V>{
  V run();
}
```

## 函数描述符
函数式接口的抽象方法的签名基本上就是Lambda表达式的签名。我们将这种抽象方法叫作函数描述符。

一套能够描述常见函数描述符的函数式接口: (java.util.function包中引入了几个新的函数式接口)

Java API中已经有了几个函数式接口，比如 Comparable、 Runnable和Callable。


Java类型要么是引用类型（比如Byte、 Integer、 Object、 List） ，要么是原始类型（比如int、 double、 byte、 char）。但是**泛型（比如Consumer<T>中的T）只能绑定到引用类型**  --  这是由泛型内部的实现方式造成的。 
* 在Java里有一个将原始类型转换为对应的引用类型的机制。这个机制叫作装箱（boxing） 。
* 相反的操作，也就是将引用类型转换为对应的原始类型，叫作拆箱（unboxing）。 
* Java还有一个自动装箱机制来帮助程序员执行这一任务：装箱和拆箱操作是自动完成的。
但这在性能方面是要付出代价的。装箱后的值本质上就是把原始类型包裹起来，并保存在堆里。因此，装箱后的值需要更多的内存，并需要额外的内存搜索来获取被包裹的原始值。

**Java 8为我们前面所说的函数式接口带来了一个专门的版本，以便在输入和输出都是原始类型时避免自动装箱的操作。**比如，在下面的代码中，使用IntPredicate就避免了对值1000进行装箱操作，但要是用Predicate<Integer>就会把参数1000装箱到一个Integer对象中：

    public interface IntPredicate{
        boolean test(int t);
    }
    IntPredicate evenNumbers = (int i) -> i % 2 == 0;  
    evenNumbers.test(1000);                                                             // 无装箱操作

    Predicate<Integer> oddNumbers = (Integer i) -> i % 2 == 1;
    oddNumbers.test(1000);                                                             //  装箱操作


## Java 8中的常用函数式接口
请记住， (T,U) -> R的表达方式展示了应当如何思考一个函数描述符。表的左侧代表了参数类型。这里它代表一个函数，具有两个参数，分别为泛型T和U，返回类型为R。

|函数式接口	|函数描述符 	 |原始类型特化	 |Sample Code       |
|---------------|----------------|---------------|------------------|
|ActionListiener|  |     |public interface ActionListener extends EventListener{<br>  void actionPerformed(ActionEvent e);<br>}|
|Callable| | |public interface Callable<V>{<br>  V call();<br> }|
| Comparator<T>	| 	 	 |               |// java.util.Comparator <br>public interface Comparator<T> { <br>    public int compare(T o1, T o2); <br>    }|
| Runnable	| | | 	 	 // java.lang.Runnable<br>public interface Runnable{<br>  public void run();<br>}|
| Predicate<T>	| T->boolean    |     	 IntPredicate, LongPredicate, DoublePredicate 	|@FunctionalInterface<br> public interface Predicate<T>{    <br>    boolean test(T t); <br>} |
| Consumer<T>   |    	 T->void|	 IntConsumer, LongConsumer, DoubleConsumer |public interface Consumer<T>{<br>    void accept(T t);<br>}| 
| Function<T, R>|  	 T->R	|   IntFunctin<R><br>IntToDoubleFunction<br>IntToLongFunction<br>LongFunction<R>	 <br>LongToDoubleFunction<br>LongToIntFunction<br> DoubleFunction<R><br>ToIntFunction<T>	<br>ToLongFunction<T><br> ToDoubleFunction<T>|public interface Function<T, R>{ <br>   R apply(T t); <br>} |
| Supplier<T>	| () -> T 	| BooleanSupplier,<br> IntSupplier,<br> LongSupplier,<br> DoubleSupplier<br>| public interface Supplier<T> {<br>    /**<br>     * Gets a result.<br>     * @return a result<br>     */<br> T get();<br>}|
|UnaryOpeartor<T>|	 T->T	| IntUnaryOperator<br> LongUnaryOperator<br>DoubleUnaryOperator	 | |
|BinaryOperator<T>|	 (T, T) -> T|	 IntBinaryOperator<br>LongBinaryOperator<br>DoubleBinaryOperator| | |BiPredicate<L, R>|	 (L, R) -> boolean| | 	 	 |
|BiConsumer<T, U>|	 (T, U) -> void	 |ObjIntConsumer<T><br>ObjLongConsumer<T><br>ObjDoulbeConsumer<T>| | |BiFunction<T, U, R>|	 (T, U) -> R	 |ToIntBiFunction<T, U>	<br>ToLongBiFunction<T, U><br>ToDoubleBiFunction<T, U>| 具有唯一一个抽象方法叫作apply|
 	 	 	 

**Lambdas及函数式接口的例子:**

|使用案例| Lambda 例子| 对应的函数式接口|
|-------|-----------|--------------|
|boolean 表达式| (List<String> list)-> list.isEmpty() | Predicate<List<String>>|
|创建对象|()->new Apple(10) |Supplier<Apple>|
|消费对象|(Apple a)->System.out.println(a.getWeight()) | Consumer<Apple) |
|从对象中提取|(String s)->s.length() | Function<String, Integer> or ToIntFunction<String> |
|合并两个值|(int a, int b)-> a*b | IntBinaryOperator |
|比较两个对象|(Apple a1, Apple a2)->a1.getWeight().compare(a2.getWeight()) | Comparator<Apple> or BiFunction<Apple, Apple, Integer> or ToIntBiFunction<Apple, Apple>|

### 异常 Lambda 还有函数式接口
* 任何函数式接口都不允许抛出受检异常（checked exception）。
* 如果你需要Lambda表达式来抛出异常，有两种办法：
  - 定义一个自己的函数式接口，并声明受检异常，
```
    @FunctionalInterface
    public interface BufferedReaderProcessor {
        String process(BufferedReader b) throws IOException;
    }
    BufferedReaderProcessor p = (BufferedReader br) -> br.readLine();
```
  - 或者把Lambda包在一个try/catch块中。

在使用一个接受函数式接口的API时，比如Function<T, R>，没有办法自己创建一个（函数式接口），这种情况下，你可以显式捕捉受检异常：
```
    Function<BufferedReader, String> f = (BufferedReader b) -> {
        try {
            return b.readLine();
        }
        catch(IOException e) {
            throw new RuntimeException(e);
        }
    };  
```

### 类型检查 
Lambda的类型是从使用Lambda的上下文推断出来的。上下文（比如，接受它传递的方法的参数，或接受它的值的局部变量）中Lambda表达式需要的类型称为目标类型.

**实例说明：**
```
 List<Apple> heavierThen150g = 
           filter(inventory, (Apple a) -> a.getWeight() > 150 );
  
 public interface Predicate<T>{             // Apple -> boolean 接受Apple 返回 boolean
        boolean test(T);                         
 }
```


类型检查过程可以分解为如下所示。sec.3.5 page: 70/374 <<Java8 in action>>
 首先，你要找出filter方法的声明。
 第二，要求它是Predicate<Apple>（目标类型）对象的第二个正式参数。
 第三， Predicate<Apple>是一个函数式接口，定义了一个叫作test的抽象方法。
 第四， test方法描述了一个函数描述符，它可以接受一个Apple，并返回一个boolean。
 最后， filter的任何实际参数都必须匹配这个要求。



#### 同样的Lambda 不同的函数式接口
有了目标类型的概念，同一个Lambda表达式就可以与不同的函数式接口联系起来，只要它们的抽象方法签名能够兼容。比如，前面提到的Callable和PrivilegedAction，这两个接口都代表着什么也不接受且返回一个泛型T的函数。 因此，下面两个赋值是有效的：

    Callable<Integer> c = () -> 42;
    PrivilegedAction<Integer> p = () -> 42;


### 菱形运算符 
Java 7中已经引入了菱形运算符（<>），利用泛型推断从上下文推断类型的思想（这一思想甚至可以追溯到更早的泛型方法）。一个类实例表达式可以出现在两个或更多不同的上下文中，并会像下面这样推断出适当的类型参数：

    List<String> listOfStrings = new ArrayList<>();
    List<Integer> listOfIntegers = new ArrayList<>();


### 特殊的void兼容规则 
如果一个Lambda的主体是一个语句表达式， 它就和一个返回void的函数描述符兼容（当然需要参数列表也兼容）。例如，以下两行都是合法的，尽管List的add方法返回了一个boolean，而不是Consumer上下文（T -> void）所要求的void：

    // Predicate返回了一个boolean
    Predicate<String> p = s -> list.add(s);
    // Consumer返回了一个void
    Consumer<String> b = s -> list.add(s);

Lambda表达式: 可以从赋值的上下文、方法调用的上下文（参数和返回值），以及类型转换的上下文中获得目标类型。

类型检查——为什么下面的代码不能编译呢？ 你该如何解决这个问题呢？
    Object o = () -> {System.out.println("Tricky example"); };
答案： Lambda表达式的上下文是Object（目标类型）。但Object不是一个函数式接口。为了解决这个问题，你可以把目标类型改成Runnable，它的函数描述符是() -> void：
    Runnable r = () -> {System.out.println("Tricky example"); };


### 类型推断 
Java编译器会从上下文（目标类型）推断出用什么函数式接口来配合Lambda表达式，这意味着它也可以推断出适合Lambda的签名，因为函数描述符可以通过目标类型来得到。这样做的好处在于，编译器可以了解Lambda表达式的参数类型，这样就可以在Lambda语法中省去标注参数类型。
    List<Apple> greenApples =
        filter(inventory, a -> "green".equals(a.getColor()));  // a 没有显示类型

    Comparator<Apple> c =
        (Apple a1, Apple a2) -> a1.getWeight().compareTo(a2.getWeight()); //没有类型推断
    Comparator<Apple> c =
        (a1, a2) -> a1.getWeight().compareTo(a2.getWeight());  // a1, a2 有类型推断

### 使用局部变量
Lambda表达式也允许使用自由变量（不是参数，而是在外层作用域中定义的变量），就像匿名类一样。 它们被称作捕获Lambda。例如，下面的Lambda捕获了portNumber变量：
     int portNumber = 1337;
     Runnable r = () -> System.out.println(portNumber);

尽管如此，还有一点点小麻烦：关于能对这些变量做什么有一些限制。 Lambda可以没有限制地捕获（也就是在其主体中引用）实例变量和静态变量。但局部变量必须显式声明为final，或事实上是final。换句话说， Lambda表达式只能捕获指派给它们的局部变量一次。（注：捕获实例变量可以被看作捕获最终局部变量this。） 例如，下面的代码无法编译，因为portNumber 变量被赋值两次：
    int portNumber = 1337;
    Runnable r = () -> System.out.println(portNumber);   <-  错误： Lambda表达式引用的
                                                                                                     局部变量必须是最终的（ final）或事实上最终的
    portNumber = 31337;

#### 对局部变量的限制
第一，实例变量和局部变量背后的实现有一个关键不同:
                实例变量都存储在堆中，而局部变量则保存在栈上。如果Lambda可以直接访问局部变量，而且Lambda是在一个线程中使用的，则使用Lambda的线程，可能会在分配该变量的线程将这个变量收回之后，去访问该变量。因此， Java在访问自由局部变量时，实际上是在访问它的副本，而不是访问原始变量。如果局部变量仅仅赋值一次那就没有什么区别了——因此就有了这个限制。
第二，这一限制不鼓励你使用改变外部变量的典型命令式编程模式（我们会在以后的各章中解释，这种模式会阻碍很容易做到的并行处理）。

### 闭包
你可能已经听说过闭包（closure，不要和Clojure编程语言混淆）这个词，你可能会想Lambda是否满足闭包的定义。用科学的说法来说，闭包就是一个函数的实例，且它可以无限制地访问那个函数的非本地变量。例如，闭包可以作为参数传递给另一个函数。它也可以访问和修改其作用域之外的变量。现在， Java 8的Lambda和匿名类可以做类似于闭包的事情：
它们可以作为参数传递给方法，并且可以访问其作用域之外的变量。但有一个限制：它们不能修改定义Lambda的方法的局部变量的内容。这些变量必须是隐式最终的。可以认为Lambda是对值封闭，而不是对变量封闭。
如前所述，这种限制存在的原因在于局部变量保存在栈上，并且隐式表示它们仅限于其所在线程。如果允许捕获可改变的局部变量，就会引发造成线程不安全的新的可能性，而这是我们不想看到的（实例变量可以，因为它们保存在堆中，而堆是在线程之间共享的） 。



## 方法引用 
### 方法引用介绍 

先前：
inventory.sort((Apple a1, Apple a2)
    -> a1.getWeight().compareTo(a2.getWeight()));

之后（使用方法引用和java.util.Comparator.comparing）：
 inventory.sort(comparing(Apple::getWeight));       // 方法引用

方法引用可以被看作仅仅调用特定方法的Lambda的一种快捷写法。它的基本思想是，如果一个Lambda代表的只是“直接调用这个方法”，那最好还是用名称来调用它，而不是去描述如何调用它。事实上，方法引用就是让你根据已有的方法实现来创建Lambda表达式。但是，显式地指明方法的名称，你的代码的可读性会更好。

它是如何工作的呢？
当你需要使用方法引用时，目标引用放在分隔符::前，方法的名称放在后面 。例如，Apple::getWeight就是引用了Apple类中定义的方法getWeight。请记住，不需要括号，因为你没有实际调用这个方法。方法引用就是Lambda表达式(Apple a) -> a.getWeight()的快捷写法。

### Lambda及其等效方法引用的例子: 

|Lambda|等效方法引用|
|------|----------|
|(Apple a)->a.getWeight()|Apple::getWeight|
|()->Thread.currentThread().dumpStack()|Thread.currentThread::dumpStack|
|(str, i)->str.substring(i)|String::substring|
|(String s)->System.out.println(s)|System.out::println|

#### 如何构建方法引用 
方法引用主要有三类：
1. 指向静态方法的方法引用 - 例如Integer的parseInt方法，写作Integer::parseInt
2. 指向任意类型实例方法的方法引用（例如String的length方法，写作String::length）
3. 指向现有对象的实例方法的方法引用（假设你有一个局部变量expensiveTransaction用于存放Transaction类型的对象，它支持实例方法getValue，那么你就可以写expensiveTransaction::getValue）。

例子：
方法引用
下列Lambda表达式的等效方法引用是什么？
(1) Function<String, Integer> stringToInteger =
(String s) -> Integer.parseInt(s);
(2) BiPredicate<List<String>, String> contains =
(list, element) -> list.contains(element);
答案如下。
(1) 这个Lambda表达式将其参数传给了Integer的静态方法parseInt。这种方法接受一
个需要解析的String，并返回一个Integer。因此，可以使用图3-5中的办法➊（Lambda表达
式调用静态方法）来重写Lambda表达式，如下所示：
Function<String, Integer> stringToInteger = Integer::parseInt;
(2) 这个Lambda使用其第一个参数，调用其contains方法。由于第一个参数是List类型
的，你可以使用图3-5中的办法➋，如下所示：
BiPredicate<List<String>, String> contains = List::contains;
这是因为，目标类型描述的函数描述符是 (List<String>,String) -> boolean，而
List::contains可以被解包成这个函数描述符。

### 构造函数引用 
对于一个现有构造函数，你可以利用它的名称和关键字new来创建它的一个引用：ClassName::new。它的功能与指向静态方法的引用类似。

例如，假设有一个构造函数**没有参数**。它**适合Supplier的签名** () -> Apple。你可以这样做：<br>
```
Supplier<Apple> c1 = Apple::new;
Apple a1 = c1.get();
```
等价于：<br>
```
Supplier<Apple> c1 = () -> new Apple();
Apple a1 = c1.get();
```

如果你的构造函数的签名是Apple(Integer weight)，那么它就**适合Function接口的签名**，于是你可以这样写：<br>
```
Function<Integer, Apple> c2 = Apple::new;
Apple a2 = c2.apply(110);
```
等价于：<br>
```
_Function<Integer, Apple> c2 = (Integer weight)->new Apple(i);_<br>
_Apple a2 = c2.apply(110);_<br>
```


一个由Integer构成的List中的每个元素都通过我们前面定义的类似的map方法传递给了Apple的构造函数，得到了一个具有不同重量苹果的List：
```
 List<Integer> weights = Arrays.asList(7, 3, 4, 10);
 List<Apple> apples = map(weights, Apple::new);

 public static List<Apple> map(List<Integer> list,
                              Function<Integer, Apple> f){
     List<Apple> result = new ArrayList<>();
     for(Integer e: list){
         result.add(f.apply(e));
     }
     return result;
 }
```
如果你有一个具有两个参数的构造函数Apple(String color, Integer weight)，那么
它就适合BiFunction接口的签名，于是你可以这样写：
```
BiFunction<String, Integer, Apple> c3 = Apple::new;
Apple c3 = c3.apply("green", 110);
```
等价于：
```
BiFunction<String, Integer, Apple> c3 = 
      (color, weight) -> new Apple(color, weight);
Apple c3 = c3.apply("green", 110);
             
```

不将构造函数实例化却能够引用它，这个功能有一些有趣的应用。
例如，你可以使用Map来将构造函数映射到字符串值。你可以创建一个giveMeFruit方法，给它一个String和一个
Integer，它就可以创建出不同重量的各种水果：
```
static Map<String, Function<Integer, Fruit>> map = new HashMap<>();

static {
    map.put("apple", Apple::new);
    map.put("orange", Orange::new);
    // etc...
}

public static Fruit giveMeFruit(String fruit, Integer weight){
    return map.get(fruit.toLowerCase())
               .apply(weight);
}
```

#### 实例-创建一个含三个参数的构造函数的函数式接口并引用
```
public interface TriFunction<T, U, V, R> {
    R apply(T t, U u, V v);
}
```
使用构造函数引用：
```
TriFunction <Integer, Integer, Integer, Color> colorFactory = Color::new;  //?RGB? 
```

## Lambda-和方法引用实例

问题： **用不同的排序策略给一个Apple列表排序** <br>
并需要展示如何把一个原始粗暴的解决方案转变得更为简明。这会用到迄今讲到的所有概念和功能：行为参数化、匿名类、 Lambda 表达式和方法引用。

最终解决方案是这样的：
```
inventory.sort(comparing(Apple::getWeight));
```

**第 1 步：传递代码**
Java 8的API已经为你提供了一个List可用的sort方法，你不用自己去实现它。那么最困难的部分已经搞定了！但是，如何把排序策略传递给sort方法呢？你看， sort方法的
签名是这样的：
void sort(Comparator<? super E> c)
它需要一个Comparator对象来比较两个Apple！这就是在Java中传递策略的方式：它们必须包裹在一个对象里。我们说sort的行为被参数化了：传递给它的排序策略不同，其行为也会不同。

第一个解决方案看上去是这样的：
```
public class AppleComparator implements Comparator<Apple> {
    public int compare(Apple a1, Apple a2){
        return a1.getWeight().compareTo(a2.getWeight());
    }
}
inventory.sort(new AppleComparator());
```
**第 2 步：使用匿名类**
使用匿名类来改进解决方案，而不是实现一个Comparator却只实例化一次：
```
inventory.sort(new Comparator<Apple>() {
    public int compare(Apple a1, Apple a2){
        return a1.getWeight().compareTo(a2.getWeight());
    }
});
```
**第 3 步：使用 Lambda 表达式**
以上解决方案仍然挺啰嗦的。 Java 8引入了Lambda表达式，它提供了一种轻量级语法来实现相同的目标： 传递代码。在需要函数式接口的地方可以使用Lambda表达式。
* 函数式接口就是仅仅定义一个抽象方法的接口
* 抽象方法的签名（称为函数描述符）描述了Lambda表达式的签名

在这里， Comparator代表了函数描述符(T, T) -> int。它具体代表的就是(Apple, Apple) -> int。
改进后的新解决方案看上去就是这样的了：
```
inventory.sort((Apple a1, Apple a2)
    -> a1.getWeight().compareTo(a2.getWeight())
);
```
**Java编译器可以根据Lambda出现的上下文来推断Lambda表达式参数的类型。**
那么解决方案就可以重写成这样：  
```
inventory.sort((a1, a2) -> a1.getWeight().compareTo(a2.getWeight()));
```
你的代码还能变得更易读一点吗？ Comparator具有一个叫作comparing的静态辅助方法，它可以接受一个Function来提取Comparable键值，并生成一个Comparator对象。它可以像下面这样用（注意你现在传递的Lambda只有一个参数： Lambda说明了如何从苹果中提取需要比较的键值）：
```
Comparator<Apple> c = Comparator.comparing((Apple a) -> a.getWeight());
```
现在你可以把代码再改得紧凑一点了：
```
import static java.util.Comparator.comparing;
inventory.sort(comparing((a) -> a.getWeight()));
```
**第 4 步：使用方法引用**
前面解释过，方法引用就是替代那些转发参数的Lambda表达式的语法糖。你可以用方法引用让你的代码更简洁（假设你静态导入了java.util.Comparator.comparing）：
```inventory.sort(comparing(Apple::getWeight));```
恭喜你，这就是你的最终解决方案！这比Java 8之前的代码好在哪儿呢？它比较短；它的意
思也很明显，并且代码读起来和问题描述差不多：“对库存进行排序，比较苹果的重量。”

## Useful methods to compose lambda expressions
Java 8 许多函数式接口，比如用于传递Lambda表达式的Comparator、Function和Predicate都提供了允许你进行复合的方法。这是什么意思呢？在实践中，这意味着你可以把多个简单的Lambda组合成复杂的表达式。比如，你可以让两个谓词(predicates)之间做一个or操作，组合成一个更大的谓词(predicate)。而且，你还可以让一个函数(function)的结果成为另一个函数(function)的输入。你可能会想，函数式接口中怎么可能有更多的方法呢？（毕竟，这违背了函数式接口的定义啊！）窍门在于，我们即将介绍的方法都是**默认方法**，也就是说它们不是抽象方法。
### Composing Comparators
例子: reverse
```inventory.sort(comparing(Apple::getWeight).reversed());```
<br>比较器链:
```
inventory.sort(comparing(Apple::getWeight)
         .reversed()
         .thenComparing(Apple::getCountry));
```

### Composing Predicates
* negate
```
Predicate<Apple> notRedApple = redApple.negate();
```
* and 
```
Predicate<Apple> redAndHeavyApple =
                redApple.and(a -> a.getWeight() > 150);
```
* or
```
Predicate<Apple> redAndHeavyAppleOrGreen =
               redApple.and(a -> a.getWeight() > 150)
               .or(a -> "green".equals(a.getColor()));
```
### Composing Functions
* andThen - andThen方法会返回一个函数，它先对输入应用一个给定函数，再对输出应用另一个函数。比如，假设有一个函数f给数字加1 (x -> x + 1)，另一个函数g给数字乘2，你可以将它们组合成一个函数h，先给数字加1，再给结果乘2：
```
Function<Integer, Integer> f = x -> x + 1;
Function<Integer, Integer> g = x -> x * 2;
Function<Integer, Integer> h = f.andThen(g);   // return 4
int result = h.apply(1);
```

* compose - 类似地使用compose方法，先把给定的函数用作compose的参数里面给的那个函
数，然后再把函数本身用于结果。比如在上一个例子里用compose的话，它将意味着f(g(x))，
而andThen则意味着g(f(x))：
```
Function<Integer, Integer> f = x -> x + 1;
Function<Integer, Integer> g = x -> x * 2;
Function<Integer, Integer> h = f.compose(g);  // return 3
//alternatively:
Function<Integer, Integer> h = g.compose(f);  // return 4
int result = h.apply(1);
```
执行顺序的数学函数解释:
```
f.andThen(g) =>  g(f(x))
f.compose(g) =>  f(g(x))
```
#### 实例
对用String表示的一封信做文本转换：
```
public class Letter{
    public static String addHeader(String text){
        return "From Raoul, Mario and Alan: " + text;
    }
    public static String addFooter(String text){
        return text + " Kind regards";
    }
    public static String checkSpelling(String text){
        return text.replaceAll("labda", "lambda");
    }
}
```
创建”流水线“ - 加上抬头，然后做拼写检查, 再加落款 ：
```
Function<String, String> addHeader = Letter::addHeader;
Function<String, String> transformationPipeline = 
                        addHeader.andThen(Letter::checkSpelling)
                                 .andThen(Letter::addFooter);
```


## Java8 Lambdas
