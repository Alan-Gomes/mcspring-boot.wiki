Since Spring was not designed to be a plugin, there are some observations before using it:

#### Importing `application.properties` ([issue #5](https://github.com/Alan-Gomes/mcspring-boot/issues/5#issuecomment-491657284))

The automatic import of the properties inside `application.properties` doesn't work, to workaround this, you can load the file before the application startup:

```java
Properties props = new Properties();
props.load(getClassLoader().getResourceAsStream("application.properties"));
// ...
SpringApplication application = new SpringApplication(loader, MyApplication.class);
application.setDefaultProperties(props);
```

#### Changing logger configuration ([issue #5](https://github.com/Alan-Gomes/mcspring-boot/issues/5#issuecomment-492054599))

The Spigot/Bukkit server already define the logger configuration, so you cannot change this from your plugin. You can change it following [this tutorial](https://www.spigotmc.org/threads/tut-how-to-configure-remove-the-layout-of-logging-in-the-spigot-console.155727/).

#### Multiple plugins using spring

Currently this is not supported due to the fact that Spring cannot be runned with multiple instances.

#### Using flyway

Spring out of the box support for Flyway does not work with the JavaPlugin class loader, but it can be fixed by configuring it manually:

```java
@Bean
@Primary
public Flyway flyway(ResourceLoader resourceLoader, DataSource dataSource) {
    Flyway flyway = new Flyway(resourceLoader.getClassLoader());
    flyway.setDataSource(dataSource);
    flyway.setLocations("classpath:sql");
    flyway.migrate();
    return flyway;
}
```

#### General `ClassNotFound` exceptions ([issue #12](https://github.com/Alan-Gomes/mcspring-boot/issues/12#issuecomment-497905640))

Using some spring starters and/or libs may lead to `ClassNotFoundException`, this is generally caused by some poorly implemented class loader scanning, to workaround this issue, you can override the thread class loader (which is widely used by spring by default):
```java
public class TestPlugin extends JavaPlugin {

    private ClassLoader defaultClassLoader;

    @Override
    public void onEnable() {
        defaultClassLoader = Thread.currentThread().getContextClassLoader();
        Thread.currentThread().setContextClassLoader(getClassLoader());
        // init code
    }

    @Override
    public void onDisable() {
        // disable code
        Thread.currentThread().setContextClassLoader(defaultClassLoader);
    }

}
```