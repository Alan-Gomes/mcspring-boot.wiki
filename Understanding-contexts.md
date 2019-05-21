Different from a regular web application, a Bukkit server does not have a concept of session,
all command and event executions are (almost) in the same thread without any definition of the sender in context
(aka who triggered the event/command).

To circumvent this limitation and allow the identification of the sender, this starter implements the `Context`,
a bean that stores senders based on the current thread id. Since almost every execution is in the same thread
(the main server thread), it is safe to store a single user per time, if the execution is asynchronous, it will use another context.

To understand this better, let's take a look on this example:

```java
@Service
class BusinessService {
    
    @Autowired
    private Context context;
    
    @Autowired
    private ChatService chatService;

    public void sudoHello(Player player) {
        context.runWithSender(player, () -> {
            chatService.sayHello();
        });
        // or, if you are already familiar with Java 8 method references
        context.runWithSender(player, chatService::sayHello);
    }

}
```

As you can see, we override the sender (player) of the current context.
With this setting, the `ChatService` and all dependent services will see the `player` as the current player in the context, also,
every method containing `@Authorize` or `@Audit` will be able to detect the this player to apply the authorization
rules or to display in the log.

**Note**: All commands and events are automatically intercepted to set the player in the context, the `runWithSender` method exists
just to handle special cases.

## Sessions
 
 Using the power of contexts, we introduce the concept of *sessions*: a per user key-value storage, which
 allows you to work using the same idea of web session. Each session lives during the player time on the server, and is
 cleared after logout.
 
The usage is pretty simple, you just need to inject a `SessionService` and done. All methods are based in a map, which
is bound to the player context, this means that the user session will be automatically managed, no worries.