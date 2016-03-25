### Usage Example

```java
@RestController
@RequestMapping("/")
public class TestController {

    @RequestMapping(value = "",method = RequestMethod.POST, produces = {MediaType.APPLICATION_JSON_VALUE})
    public void api(@Absent("PAGE_IDX") Optional<Integer> pageIdx,
                    @Absent @VInteger(min = 0, max = 10) Optional<Integer> pageMax,
                    @Required("MODE") Long mode,
                    @Required(nullable = true) @VString(min = 1, max = 32, regex = "*") String userName) {

    }

}
```

### Usage Explanations

#### Strategy Annotations (@VString、@VInteger、@VDouble ...)

Strategy Annotation denotes a certain validation and assembling(type converting) strategy. For example, `@VInteger(min = 1, max = 100) Integer abcd` means Kotsu will automatically extract parameter `abcd` and validate as a `Integer` value between 1 ~ 100 and then convert it to `Integer` value and return it. Strategy Annotations does not function itself. It has to be accompanied with `@Absent` or `@Required`.

#### @Absent

`@Absent` means this input parameter may be absent (There is a significant difference between 'may be null or may be absent'). The return type of a `@Absent` annotated variable type must be `Optional<T>`. `@Absent` has two variables: 

1. `String value()` - Validation and assemble strategy, default `""` as none, we will come to this later.
2. `boolean nullable()` - Whether null value input is legal, default is `false`;

> `@Absent("PAGE_IDX") Optional<Integer> pageIdx`

If strategy `"PAGE_IDX"` denotes `@VInteger(min = 0, max = 100)`