We all tired of creating separated listener classes, register listener class in main class and copy, paste same basic event checks, aren't we? (I don't know you but I am...) Let me show how useful **Duck Event** is!

_Duck Scheduler tries its best to not going outside of the pure bukkit/spigot canvas. Therefore, it uses a lot of bukkit/spigot feature instead of complex Java. I am not saying it is good but you can consider this library as a part of the root source code._

## Scenario 1
We want to listen block break event for only stone blocks and we also don't want to listen cancelled event.
```java
DuckLibrary.registerEvent(BlockBreakEvent.class)
        .filter(DuckEvent.Filter.IGNORE_CANCELLED)
        .filter(event -> event.getBlock().getType() == Material.STONE)
        .consume(event -> event.getPlayer().sendMessage("Why did you break me? -STONE"));
```
No, you **don't** have to create a new class implements Listener, register it in main instance and check if it is cancelled or not!


Since we can create events with methods, why don't we add some unique features? You are right!

## Scenario 2
We want to listen player toggle sneak event for only 3 times but we also want to unregister it after 5 seconds.
```java
DuckLibrary.registerEvent(PlayerToggleSneakEvent.class, EventPriority.MONITOR)
        .filter(DuckEvent.Filter.IGNORE_CANCELLED)
        .filter(PlayerToggleSneakEvent::isSneaking)
        .expire(5, TimeUnit.SECONDS)
        .limit(3)
        .consume(event -> event.getPlayer().sendMessage("You sneaked!"));
```
