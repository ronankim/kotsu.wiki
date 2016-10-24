### When to use

There are always frequently using parameters. For example, page index、page max、user name、search type、phone... Their Annotation Strategy is always the same. We may want to simplify the expression of such a specific frequently-using strategy, by a simple strategy string, like `@Required("PAGE_IDX")`. In this way, you may only specify the strategy once and you should never remember the exact strategy and use this strategy string anywhere.

### Usage Example

You can implement `ek.kotsu.common.StrategyMapper` and put it anywhere you want as long as this implementation can be component-scanned out. Please remember to add `org.springframework.stereotype.Component`.

```java
@Component
public class Mapper implements StrategyMapper {

    /*
     * GENERAL
     */
    @VInteger(min = 1, max = 10)
    public static final int PAGE_MAX = 1000;

    @VInteger(min = 0)
    public static final int PAGE_IDX = 1001;

    /*
     * USER
     */
    @VString(min = 1, max = 16)
    public static final int USER_NAME = 2000;

    @VString(among = {"admin", "user"})
    public static final int USER_TYPE = 2001;

}
```

Now, `@Required(Mapper.PAGE_IDX) Integer pageIdx` is equivalent to `@Required @VInteger(min = 0) Integer pageIdx`. 

```java
    @RequestMapping(value = "",method = RequestMethod.POST, produces = {MediaType.APPLICATION_JSON_VALUE})
    public void api(@Required @VInteger(min = 1) Integer pageIdx) {
        // you can replace this, simply put @Required(Mapper.PAGE_IDX)
    }
```