# Lambda Notes

## Java 8中有效的Lambda表达式:

## 函数式接口


## 函数描述符

函数式接口的抽象方法的签名基本上就是Lambda表达式的签名。我们将这种抽象方法叫作函数描述符。

一套能够描述常见函数描述符的函数式接口: (java.util.function包中引入了几个新的函数式接口)

Java API中已经有了几个函数式接口，比如 Comparable、 Runnable和Callable。




Java类型要么是引用类型（比如Byte、 Integer、 Object、 List） ，要么是原始类型（比如int、 double、 byte、 char）。但是泛型（比如Consumer<T>中的T）只能绑定到引用类型  --  这是由泛型内部的实现方式造成的。 
在Java里有一个将原始类型转换为对应的引用类型的机制。这个机制叫作装箱（boxing） 。
相反的操作，也就是将引用类型转换为对应的原始类型，叫作拆箱（unboxing）。 
Java还有一个自动装箱机制来帮助程序员执行这一任务：装箱和拆箱操作是自动完成的。
但这在性能方面是要付出代价的。装箱后的值本质上就是把原始类型包裹起来，并保存在堆里。因此，装箱后的值需要更多的内存，并需要额外的内存搜索来获取被包裹的原始值。

**Java 8为我们前面所说的函数式接口带来了一个专门的版本，以便在输入和输出都是原始类型时避免自动装箱的操作。**比如，在下面的代码中，使用IntPredicate就避免了对值1000进行装箱操作，但要是用Predicate<Integer>就会把参数1000装箱到一个Integer对象中：

    public interface IntPredicate{
        boolean test(int t);
    }
    IntPredicate evenNumbers = (int i) -> i % 2 == 0;  
    evenNumbers.test(1000);                                                             // 无装箱操作

    Predicate<Integer> oddNumbers = (Integer i) -> i % 2 == 1;
    oddNumbers.test(1000);                                                             //  装箱操作




      Java 8中的常用函数式接口
请记住， (T,U) -> R的表达方式展示了应当如何思考一个函数描述符。表的左侧代表了参数类型。这里它代表一个函数，具有两个参数，分别为泛型T和U，返回类型为R。

|函数式接口	|函数描述符 	 |原始类型特化	 |Sample Code       |
|---------------|----------------|---------------|------------------|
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
|boolean 表达式| (List<String> list)-> list.isEmpty() | Predicate<List<String>>|
|创建对象|()->new Apple(10) |Supplier<Apple>|
|消费对象|(Apple a)->System.out.println(a.getWeight()) | Consumer<Apple) |
|从对象中提取|(String s)->s.length() | Function<String, Integer> or ToIntFunction<String> |
|合并两个值|(int a, int b)-> a*b | IntBinaryOperator |
|比较两个对象|(Apple a1, Apple a2)->a1.getWeight().compare(a2.getWeight()) | Comparator<Apple> or BiFunction<Apple, Apple, Integer> or ToIntBiFunction<Apple, Apple>|


