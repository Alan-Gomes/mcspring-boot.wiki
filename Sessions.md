Using the power of [contexts](https://github.com/Alan-Gomes/mcspring-boot/wiki/Understanding-contexts), we introduce the concept of *sessions*: a per user key-value storage, which
allows you to work using the same idea of web session. Each session lives during the player time on the server, and is
cleared after logout.
 
The usage is pretty simple, you just need to inject a `SessionService` and done. All methods are based in a map, which
is bound to the player context, this means that the user session will be automatically managed, no worries.

Some examples: 
```java
@Autowired
private SessionService sessionService;

public void authenticate() {
    sessionService.current().put("authenticated", true);
}

public boolean isAuthenticated() {
    return (boolean) sessionService.current().get("authenticated");
}
```

The above methods will operate only with the current player on context, being totally isolated and providing security to your plugin.