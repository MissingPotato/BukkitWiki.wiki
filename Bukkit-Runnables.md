
The bukkit runnable is amazing for waiting for a while before running some code, this works great in many cases, especially cooldowns on items!

```java
// Somewhere where you can access it if needed it.
// You can also write BukkitRunnable runnable = new Bukk...
BukkitRunnable runnable;


// In the code
runnable = new BukkitRunnable() {
    @Override
    public void run() {
        // Run your code here;
    }
};
runnable.runTaskLater(plugin, 20*15);
```