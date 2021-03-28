
A CallResult object represents a value of two possible types, a Failure or a Success.
In this example, if this is a failure, `client.user().getCurrentUser()` will return a `CallResult.Failure`,
otherwise it will return a `CallResult.Success`. CallResult, is a simplified version of the vavr `Either` and provide you a powerful API based on lambdas.
Thus, you are not dependent on vavr if you do not wish to use it.

### CallResult usage examples

For this example we want to get the current user (based on the given api key) :
```java
CallResult<Seq<CoinbaseError>, User> currentUser = client.user().getCurrentUser();
```

Then, as explained, a CallResult can contain a value representing a failure or a success. So imagine we want to access the user inside this CallResult.
We can use multiple methods :
```java
currentUser.get(); //Get the user. Throws exception if this is a failure
currentUser.getOrNull(); //Get the user or return null if this is a failure
currentUser.getOrElse(User.builder()[...].build()); //Get the user or return the given user if this is a failure
currentUser.getOrElse(() -> myInstruction()) //Get the user or execute myInstruction() if this is a failure
currentUser.getOrElseThrow(() -> new RuntimeException()); //Get the user or throws a new exception if this is a failure
currentUser.getOrElseTry(OneClass::methodToInvoke); //Get the underlying user or the result of Try.of(theSupplier).get()
```

Now, imagine that we want to map the underlying user to another thing :
```java
currentUser.map(User::getId) //This method maps the value of this CallResult if it is a Success and performs no operation if this is a Failure.
```

Note that the map is also available for the Failure side of a CallResult using `mapFailure()` :
```java
currentUser.mapFailure(coinbaseErrors -> coinbaseErrors.map(CoinbaseError::getMessage)); //Transform the CoinbaseErrors to a list of messages if this is a failure. Do nothing otherwise.
```

CallResult also gives you access to useful methods like:
```java
currentUser.isSuccess(); //Return true if this is a success, false otherwise
currentUser.isFailure(); //Return true if this is a failure, false otherwise
currentUser.isEmpty(); //Return true if this a success with an underlying value, false otherwise
```

Many other methods are available in the CallResult api, like `peek()`, `bimap()`, `flatMap()`, `orElse()`, `fold()`, `toOption()`, `toJavaOptional()` ...
