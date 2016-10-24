### What can I customize?

* Extractor
* Validator
* Assembler
* Strategy Annotation(add a customized strategy annotation like `@VTimestamp`、`@VJson`)

Extending of above components are not required to change the source code. You can simply define your own component and link it to Kotsu.

### Extractor Customization

Implement `ek.kotsu.extractor.Extractor`.

```java
@Component
public class ExampleExtractor implements Extractor {

    @Override
    public boolean support(String contentType) {
        // whether this extractor supports this content type.
    }

    @Override
    public Optional<String> extract(NativeWebRequest webRequest, String paramName) {
        // get extract parameter from webRequest and return.
    }
}
```

Please remember to add `@Component` and put this to anywhere component-scaning can reach in your project.

### Validator Customization

Implement `ek.kotsu.validator.Validator`. 

> Example:

```java
@Component
public class IntegerValidator implements Validator {

    @Override
    public boolean support(Annotation strategyAnnotation) {
        return strategyAnnotation.annotationType().equals(VInteger.class);
    }

    @Override
    public ValidResult validate(String input, String parameterName, Annotation strategyAnnotation) {
        VInteger vInteger = (VInteger) strategyAnnotation;
        int min = vInteger.min();
        int max = vInteger.max();
        if (min > Integer.parseInt(input) || max < Integer.parseInt(input)) {
            return new ValidResult(false, parameterName + " is not between " + min + " to " + max);
        }
        return new ValidResult(true);
    }
}
```

Please remember to add `@Component` and put this to anywhere component-scaning can reach in your project.

### Assembler Customization

Implement `ek.kotsu.assembler.Assembler`. 

> Example:

```java
@Component
public class IntegerAssembler implements Assembler {

    @Override
    public boolean support(Class targetObjectType) {
        return targetObjectType.equals(Integer.class);
    }

    @Override
    public Object assemble(String input, Class targetObjectType) {
        return Integer.valueOf(input);
    }

}
```

Please remember to add `@Component` and put this to anywhere component-scaning can reach in your project.

### Strategy Annotation Customization

For example, I want to add a strategy annotation for type `java.sql.Timestamp`.

> Create a strategy annotation.

```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.PARAMETER, ElementType.FIELD})
@CustomValid(Timestamp.class) //ek.kotsu.basic.annotation.CustomValid
public @interface VTimestamp {

    // actually you don't have to name it V**

    // add anything you want to validate for this type. In this example I want to add min() and max().
    
    String min() default "1970-01-01 00:00:00.000";

    String max() default "3000-01-01 00:00:00.000";
}
```

Put this anywhere in your project. Doesn't not require to be component-scaning reach-able.

> Create a validator.

Please refer to the example above.

> Create a assembler.

Please refer to the example above.

> User it.

Finally you can use this customized `@VTimestamp` in handler methods.

```java
    @RequestMapping(value = "",method = RequestMethod.POST, produces = {MediaType.APPLICATION_JSON_VALUE})
    public void api(@Absent @VTimestamp(min = "2015-12-20 00:00:00")) Optional<Timestamp> time1,
                    @Required @VTimestamp Timestamp time2) {

    }
```

Or in [`StrategyMapper`](https://github.com/ronankim/kotsu/wiki/StrategyMapper).

```java
@Component
public class Mapper implements StrategyMapper {

    /*
     * GENERAL
     */
    @VTimestamp
    public static final int TIMESTAMP = 1000;

}
```
