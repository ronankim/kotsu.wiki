### Catch Exceptions

`SyntaxException` and other Runtime Exceptions are thrown by Kotsu resolvers. I recommend you to catch these exceptions by customizing `org.springframework.web.servlet.HandlerExceptionResolver`. You can put it anywhere in your project.

Code:

```java
public class GlobalExceptionResolver implements HandlerExceptionResolver {

    @Override
    public ModelAndView resolveException(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) {
        if (ex instanceof SyntaxException) {
            String message = ex.getMessage();
            // do something...
        }
        return null;
    }

}
```

Config XML:

```xml
<bean class="where.you.put.it.GlobalExceptionResolver" />
```