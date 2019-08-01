# Actionbar
Simply import this class whenever you need to send a player a message.  
Use `Actionbar.sendToPlayer(player, "Your Message");`  
It does support symbols/colors  

```java
import net.md_5.bungee.api.ChatMessageType;
import net.md_5.bungee.api.chat.TextComponent;
import net.minecraft.server.v1_14_R1.PacketPlayOutChat;
import net.serverloop.ChunkByteCore.diverse.Singleton;
import org.bukkit.Server;
import org.bukkit.entity.Player;

public class ActionBar {
    private PacketPlayOutChat packet;

    public static void sendToPlayer(Player p, String msg) {
        Server server = Singleton.getInstance().plugin.getServer();

        p.spigot().sendMessage(ChatMessageType.ACTION_BAR, new TextComponent(msg));
    }
}
```  
## Result
![](https://github.com/MissingPotato/BukkitWiki/blob/master/images/AB%7CBB%7CTL/ActionBar.png?raw=true)__
__
  
# Tablist
Here's an example of a tablist and it's result
```java
public static void SetupTabList(Player p) {
    try {
        p.setPlayerListHeader(ChatColor.YELLOW + "" + ChatColor.BOLD + "PLAY.CHUNKBYTE.COM\n ");
        p.setPlayerListFooter(ChatColor.RED + "\n" + ChatColor.GREEN + "Players: " + ChatColor.BOLD + Bukkit.getServer().getOnlinePlayers().size() + "/" + "50");
    } catch (Exception ex) {
        ex.printStackTrace();
    }
}
```
## Result
![](https://github.com/MissingPotato/BukkitWiki/blob/master/images/AB%7CBB%7CTL/Tablist%20PlayerList.png?raw=true)