### Requirements

1. Java 8.
2. Spring Web MVC or Spring boot.
3. Latest Version of Kotsu.

### Configurations

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:mvc="http://www.springframework.org/schema/mvc"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd http://www.springframework.org/schema/mvc http://www.springframework.org/schema/mvc/spring-mvc.xsd">

    <context:component-scan base-package="ek.kotsu" />

    <mvc:annotation-driven>
        <mvc:argument-resolvers>
            <bean class="ek.kotsu.resolver.AbsentParamResolver" />
            <bean class="ek.kotsu.resolver.RequiredParamResolver" />
        </mvc:argument-resolvers>
    </mvc:annotation-driven>

</beans>
```