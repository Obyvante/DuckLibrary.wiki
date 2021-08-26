**Schedulers**

It is basic scheduler builder for your server. It just make schedulers more easier to use and understandable.

For building sync scheduler, you can use;
```java
DuckLibrary.runSyncScheduler(() -> Bukkit.getOnlinePlayers().forEach(player -> player.sendMessage("Sync task test!")));
```
For building async scheduler, you can use;
```java
DuckLibrary.runAsyncScheduler(() -> DuckLibrary.getLogger().debug("Result: " + Math.sin(360)));
```

As I told you above, it just make it simple. Let's imagine you want to create delayed and repeatable scheduler. You first need to find the function for that, calculate ticks(20 tick equals 1 seconds etc.) and here we go, you spent a lot of time on it!

Instead of doing that what about creating a **Duck Scheduler** and simply add wanted features easily? Let me show you how to do it!
```java
DuckLibrary.createSyncScheduler()
        .after(10, TimeUnit.SECONDS)
        .every(1, TimeUnit.SECONDS)
        .run(() -> {
            Bukkit.getOnlinePlayers().forEach(player -> player.sendMessage("Ducks are best!"));
        });
```