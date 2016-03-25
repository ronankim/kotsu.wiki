### What can I customize?

* Extractor
* Validator
* Assembler
* Strategy Annotation(add a customized strategy annotation like `@VTimestamp`、`@VJson`)

Extending of above components are not required to change the source code. You can simply define your own component and link it to Kotsu.

### Extractor Customization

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

Please remember to add `@Component` and put this to somewhere component-scaning can reach.

### Validator Customization

### Assembler Customization

### Strategy Annotation Customization