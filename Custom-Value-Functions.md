## Custom Value Functions

Custom value functions are similar to variables, they are defined on query syntax and resolved during the AST building time. You can register your own invoker class which is responsible for resolve the value invoking the function itself or use the default implementation available on DefaultCustomFunctionInvoker class.

### Own Invoker
To create your own function invoker you need implementing the interface CustomFunctionInvoker and pass it as parameter on the withCustomFunctionInvoker function of the ParserConfig builder.

```java
public class HelloFunctionInvoker implements CustomFunctionInvoker {
    @Override
    public Object invoke(String function, Object... args) {
        return "Hello function";
    }

    @Override
    public boolean canHandle(String function, Object... args) {
        return function.equalsIgnoreCase("sayHello");
    }
}
```

### Default Invoker Implementation 
The default invoker implementation provides a few builtin functions for Temporal and String objects. You can also register your own functions using the 'with' method of the DefaultCustomFunctionInvoker class defining or not the priority of the resolver class over the others functions. The lower the value, the higher the priority

```java

//Create the Default Invoker and add the implementation of the function @sayHello() with a high priority
DefaultCustomFunctionInvoker invoker = DefaultCustomFunctionInvoker.with(new HelloFunctionInvoker());
    
//Config object to be passed on parse the query
ParserConfig config = ParserConfig.builder()
                                  .withCustomFunctionInvoker(invoker)
                                  .build();
```

```java
//Create the Default Invoker and add the implementation of the function @sayHello() with a high priority
CustomFunction prioritizedInvoker = CustomFunction.of(new HelloFunctionInvoker(), -1000);
DefaultCustomFunctionInvoker invoker = DefaultCustomFunctionInvoker.with(prioritizedInvoker);
```

### Query Examples

```sql
select name, age where createDate = @plusDays(@today(), -1) and age > 10

select id where greetings = @sayHello()
```