> "I love writing authentication and authorization code." ~ No Developer Ever.

Creating authorization/permission checking code is really boring, to make it easier, this starter implements the `@Authorize`
annotation, which allows you to define rules to prevent some method to be ran by some players.

The annotation expects a expression in [Spring Expression Language (SpEL)](https://docs.spring.io/spring/docs/3.0.x/reference/expressions.html#expressions-language-ref)
which will be evaluated over the player in the current [context](https://github.com/Alan-Gomes/mcspring-boot/wiki/Understanding-contexts). If the expression evaluates to `false` or there's
no player in the context, the method will automatically throw a `PermissionDeniedException` and `PlayerNotFoundException`, respectively.

Example:

```java
@Authorize("hasPermission('myplugin.dosomething') or getHealth() > 10")
public void doSomething() {
    
}
```

**WARNING**: Due to a limitation in the [Picocli](http://picocli.info/) reflection implementation, the use of `@Authorize`
 as well as `@Synchronize` and `@Audit` is not supported on command classes, it is highly recommended to make use of these 
 features in a separate class, for example: a service.