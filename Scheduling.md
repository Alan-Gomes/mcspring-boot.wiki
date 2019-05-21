Creating scheduled tasks is easier than ever, you can simply use the `Scheduler` bean, which allows you to create the tasks
 without needing to have a reference to the `Plugin` or `Server`. This custom scheduler also keeps the current context
 during the execution(s), everything just works.
 
 Example:
 
 ```java
 @Service
 class AnnounceService {
    
     @Autowired
     private Scheduler scheduler;
     
     @Autowired
     private Context context;
     
     @Autowired
     private ChatService chatService;
 
     public void announce(String message, long delay) {
         scheduler.scheduleSyncDelayedTask(() -> {
             chatService.broadcast(context.getPlayer().getName() + " said " + message);
         }, delay);
     }
 
 }
 ```