The Spigot Spring Boot Starter comes with a [out of the box autocompletion system](https://media.giphy.com/media/dvOAgpfAGD9DjM4UZG/source.gif), which provides a powerful and extensible support for the Minecraft command autocompletion feature. By default, all subcommands are suggested, as well as `Player`, `World` and enum parameters.

To create custom completions, you can use the `completionCandidates` option of `@Parameters`, defining a `Iterable<String>` class which will provide all the completions. Example:

```java
@Component
public class FriendSuggestionProvider implements Iterable<String> {

    @Autowired
    private FriendService friendService;

    @Autowired
    private Context context;

    @Override
    public Iterator<String> iterator() {
        return friendService.findFriends(context.getSender()).stream()
                    .map(Friend::getName)
                    .collect(Collectors.toList())
                    .iterator();
    }

}
```
```java
@Component
@CommandLine.Command(name = "addfriend")
public class AddFriendCommand {

    @CommandLine.Parameters(index = "0", completionCandidates = FriendSuggestionProvider.class)
    private String friend;
}
```