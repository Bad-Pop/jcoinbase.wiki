## The JCoinbaseClient class

The JCoinbaseClient class is the main class of the library. Once an object of this type is instantiated, you will have
access to all the functionalities of JCoinbase.

[See the complete JCoinbaseClient documentation](https://github.com/Bad-Pop/jcoinbase/wiki/JCoinbaseClient)

___

## The JCoinbaseClientFactory class

The JCoinbaseClientFactory class is the second most important class. It is through this class that you will be able to
build instances of the JCoinbaseClient class.

[See the complete JCoinbaseClientFactory documentation](https://github.com/Bad-Pop/jcoinbase/wiki/JCoinbaseClientFactory)

___

## The CallResult class

A CallResult<L, R> object represents a value of two possible types, a `Failure<L>` or a `Success<R>`.

CallResult, is a simplified version of the vavr `Either` and provide you a powerful API based on lambdas. Thus, you are
not dependent on vavr if you do not wish to use it.

[See the complete CallResult documentation](https://github.com/Bad-Pop/jcoinbase/wiki/CallResult)

___