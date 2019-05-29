##### Table of Contents  
[Lambda Notes](#Lambda-Notes) <br>
[Java 8中有效的Lambda表达式](#Java-8中有效的Lambda表达式) <br>
[函数式接口](#函数式接口)<br>
[函数描述符](#函数描述符)<br>
[方法引用](#方法引用)<br>
 *[方法引用介绍](#方法引用介绍)<br>
 *[如何构建方法引用](#如何构建方法引用) <br>
 *[构造函数引用](#构造函数引用)<br>
[Java 8中的常用函数式接口](*Java-8中的常用函数式接口)
# Lambda Notes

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
| Supplier<T>	| () -> T 	| BooleanSupplier,<br> IntSupplier,<br> LongSupplier,<br> DoubleSupplier<br>| |
|UnaryOpeartor<T>|	 T->T	| IntUnaryOperator<br> LongUnaryOperator<br>DoubleUnaryOperator	 | |
|BinaryOperator<T>|	 (T, T) -> T|	 IntBinaryOperator<br>LongBinaryOperator<br>DoubleBinaryOperator| | |BiPredicate<L, R>|	 (L, R) -> boolean| | 	 	 |
|BiConsumer<T, U>|	 (T, U) -> void	 |ObjIntConsumer<T><br>ObjLongConsumer<T><br>ObjDoulbeConsumer<T>| | |BiFunction<T, U, R>|	 (T, U) -> R	 |ToIntBiFunction<T, U>	<br>ToLongBiFunction<T, U><br>ToDoubleBiFunction<T, U>| |
 	 	 	 

Lambdas及函数式接口的例子:

|使用案例| Lambda 例子| 对应的函数式接口|
|-------|-----------|--------------|
|boolean 表达式| (List<String> list)-> list.isEmpty() | Predicate<List<String>>|
|创建对象|()->new Apple(10) |Supplier<Apple>|
|消费对象|(Apple a)->System.out.println(a.getWeight()) | Consumer<Apple) |
|从对象中提取|(String s)->s.length() | Function<String, Integer> or ToIntFunction<String> |
|合并两个值|(int a, int b)-> a*b | IntBinaryOperator |
|比较两个对象|(Apple a1, Apple a2)->a1.getWeight().compare(a2.getWeight()) | Comparator<Apple> or BiFunction<Apple, Apple, Integer> or ToIntBiFunction<Apple, Apple>|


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

Lambda及其等效方法引用的例子:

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
_Supplier<Apple> c1 = Apple::new;_<br>
_Apple a1 = c1.get();_<br>
```
等价于：<br>
```
_Supplier<Apple> c1 = () -> new Apple();_<br>
_Apple a1 = c1.get()_<br>
```

如果你的构造函数的签名是Apple(Integer weight)，那么它就**适合Function接口的签名**，于是你可以这样写：<br>
```
_Function<Integer, Apple> c2 = Apple::new;_<br>
_Apple a2 = c2.apply(110);_<br>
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

实例：创建一个含三个参数的构造函数的函数式接口 并引用
```
public interface TriFunction<T, U, V, R> {
    R apply(T t, U u, V v);
}
```
使用构造函数引用：
```
TriFunction <Integer, Integer, Integer, Color> colorFactory = Color::new;  //?RGB? 
```