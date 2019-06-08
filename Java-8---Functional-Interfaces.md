[Common Functional Interfaces](http://www.informit.com/articles/article.aspx?p=2171751&seqNum=3)<br>

|Interface|Parameter Types|Return Type|Abstract Method|DESC.|Other Methods|
|---|---|-----------|------------|--------|----------|
|Runnable|none|void|run|Runs an action without arguments or return values| |
|Supplier<T>|none|T|get|Supplies a value of type T| |
|Consumer<T>|T|void|accept|Consumes a value of type T |chain|
|BiConsumer<T,U>|T,U|void|accept|Consumes values of type T and U| chain|
|Function<T, R>|T|R|apply|A function with argument of type T| compose,<br>andThen,<br>identity|
|BiFunction<T,U,R>|T,U|R|apply|A function with args of type T & U|andThen|
|UnaryOperator<T>|T|T|apply|A unary operator on the type T|compose,<br>andThen,<br>identity|
|BinaryOperator<T>|T,T|T|apply|A binary operator on the type T| andThen|
|Predicate<T>|T|boolean|test|A Boolean-valued function|and,or,<br>negate,<br>isEqual|
|BiPredicate<T,U>|T,U|boolean|test| A Boolean-valuded function with two args|and,or,<br>negate|