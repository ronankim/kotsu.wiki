### Basic Usages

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

#### @Absent

`@Absent` has two variables: 

1. `String value()` - Validation and assemble strategy, default `""` as none, we will come to this later.
2. `boolean nullable()` - Whether null value input is legal, default is `false`;
