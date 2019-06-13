The first step is to add the Spring boot starter to your project

```xml
<dependency>
  <groupId>dev.alangomes</groupId>
  <artifactId>spigot-spring-boot-starter</artifactId>
  <version>0.19.0</version>
</dependency>
```

Create a class to configure the Spring boot application

```java
@SpringBootApplication(scanBasePackages = "me.test.testplugin")
public class Application {

}
```

Then create the plugin main class using the standard spring initialization, just adding the `SpringSpigotInitializer` initializer.  

<a name="initialization"></a> 
```java
public class ExamplePlugin extends JavaPlugin {

    private ConfigurableApplicationContext context;

    @Override
    public void onEnable() {
        saveDefaultConfig();
        ResourceLoader loader = new DefaultResourceLoader(getClassLoader());
        SpringApplication application = new SpringApplication(loader, Application.class);
        application.addInitializers(new SpringSpigotInitializer(this));
        context = application.run();
    }

    @Override
    public void onDisable() {
        context.close();
        context = null;
    }

}
```

And that's it! Your plugin is ready to use all features from Picocli and Spring Boot!

> **Note**: If you are getting a `No auto configuration classes found in META-INF/spring.factories` error, it means
that your build configuration must be wrong, see [this issue](https://github.com/Alan-Gomes/mcspring-boot/issues/12#issuecomment-497897220) for more details.