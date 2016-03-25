### When to use

There are always frequently using parameters. For example, page index、page max、user name、search type、phone... Their Annotation Strategy is always the same. 

### Usage Example

You can implement `ek.kotsu.common.StrategyMapper` and put it anywhere you want as long as this implementation can be component-scanned out.

```java
@Component
public class ValidMapper implements StrategyMapper {

    /*
     * GENERAL
     */
    @VInteger(min = 1, max = 10)
    public String PAGE_MAX;

    @VInteger(min = 1)
    public String PAGE_IDX;

    /*
     * USER
     */
    @VString(min = 1, max = 16)
    public String USER_NAME;

    @VString(among = {"admin", "user"})
    public String USER_TYPE;

}
```