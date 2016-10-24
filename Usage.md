### Usage Example

```java
@RestController
@RequestMapping("/")
public class TestController {

    @RequestMapping(value = "",method = RequestMethod.POST, produces = {MediaType.APPLICATION_JSON_VALUE})
    public void api(@Absent(Mapper.PAGE_IDX) Optional<Integer> pageIdx,
                    @Absent @VInteger(min = 0, max = 10) Optional<Integer> pageMax,
                    @Required(Mapper.MODE) Long mode,
                    @Required(nullable = true) @VString(min = 1, max = 8, regex = "*") String userName) {

    }

}
```

### Usage Explanations

#### Strategy Annotations (@VString、@VInteger、@VDouble ...)

Strategy Annotation denotes a certain validation and assembling(type converting) strategy. These can be used as a complement for `@Absent`、`@Required` or [`StrategyMapper`](https://github.com/ronankim/kotsu/wiki/StrategyMapper). 

For example, `@VInteger(min = 1, max = 100) Integer abcd` means Kotsu will automatically extract parameter `abcd` and validate as a `Integer` value between 1 ~ 100 and then convert it to `Integer` value and return it. 

Strategy Annotations does not function itself. It has to be accompanied with `@Absent` or `@Required`.

#### @Absent

`@Absent` means this input parameter may be absent (There is a significant difference between 'may be null or may be absent'). The return type of a `@Absent` annotated variable type must be `Optional<T>`. `@Absent` has two variables: 

1. `String value()` - Validation and assemble strategy, default `""` as none.
2. `boolean nullable()` - Whether null value input is legal, default is `false`;

> `@Absent(Mapper.PAGE_IDX) Optional<Integer> pageIdx`

`Mapper.PAGE_IDX` denotes a certain strategy which you can pre-define in [`StrategyMapper`](https://github.com/ronankim/kotsu/wiki/StrategyMapper)(which actually is a integer). For example if `Mapper.PAGE_IDX` pre-defined as `@VInteger(min = 0)`, then:

1. `{}`, this is legal, `pageIdx` itself will be `null`.
2. `{"pageIdx": null}` is illegal, there will be a SyntaxException thrown by Kotsu resolver.
3. `{"pageIdx": "1"}` is legal, `pageIdx.get()` will return Integer 1.
4. `{"pageIdx": 10}` is legal, `pageIdx.get()` will return 10.
5. `{"pageIdx": -3}` is illegal, there will be a SyntaxException thrown by Kotsu resolver.

#### @Required

`@Required` means this parameter cannot be absent(as we addressed before there is difference between "absent" and "null  value"). `@Required` has two variables: 

1. `String value()` - Validation and assemble strategy, default `""` as none.
2. `boolean nullable()` - Whether null value input is legal, default is `false`;

> @Required(nullable = true) @VString(min = 1, max = 8, regex = "*") String userName

In this case, there is no strategy indication in `@Required`, so a specific Strategy Annotation(`@VString(min = 1, max = 8, regex = "*")`) must be followed.

1. `{}` is illegal, there will be a SyntaxException thrown by Kotsu resolver.
2. `{"userName": null}` is legal, `userName` will be `null`.
3. `{"userName": 3}` is legal, `userName` will be `"3"`.
4. `{"userName": "hello"}` is legal, `userName` will be `"hello"`.
5. `{"userName": "abcdefghijk"}` is illegal, there will be a SyntaxException thrown by Kotsu resolver.