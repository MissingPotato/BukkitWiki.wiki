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