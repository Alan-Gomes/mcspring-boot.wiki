Is really easy to retrieve configuration properties, you can use the `@DynamicValue` annotation, it will automatically
lookup your `config.yml` to find the value, otherwise will fallback to the framework's properties.

Example:

```java
@DynamicValue("${command.delay}")
private Instance<Integer> commandDelay;
```

You can also use Spring built-in `@Value` annotation, which works the same way, but doesn't support configuration reloading.