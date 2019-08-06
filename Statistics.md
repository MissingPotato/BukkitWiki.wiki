Implements a function to get a player's statistics based on a path to the stats json file from the world folder.  
To run the function you do `getPlayerStat(uuid, "world", "stats/minecraft:killed/minecraft:chicken/")` and it will return the value as a STRING.  
#### The following class also includes a command with autocomplete

```java
package net.serverloop.ChunkByteCore.diverse;

import com.google.gson.JsonElement;
import net.serverloop.ChunkByteCore.Main;
import org.bukkit.Bukkit;
import org.bukkit.ChatColor;
import org.bukkit.OfflinePlayer;
import org.bukkit.World;
import org.bukkit.command.Command;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.CommandSender;
import org.bukkit.command.TabCompleter;
import org.bukkit.entity.Player;
import org.bukkit.scoreboard.Objective;
import org.json.simple.JSONObject;
import org.json.simple.parser.JSONParser;

import java.io.File;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.*;

public class PlayerStatistics implements CommandExecutor, TabCompleter {
    Main plugin;

    public PlayerStatistics(Main _plugin) {
        this.plugin = _plugin;
        this.plugin.getCommand("stats").setExecutor(this::onCommand);
        this.plugin.getCommand("stats").setTabCompleter(this::onTabComplete);
    }

    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        if (!sender.hasPermission("ChunkByte.developer.stats")) {
            sender.sendMessage(ChatColor.RED + "DEVELOPER COMMAND || Insufficient Permission");
            return false;
        }

        if (args.length < 2) {
            sender.sendMessage(ChatColor.RED + "Usage: /stats <player> <path> [to] [statistic]");
            return false;
        }
        String path = "";
        UUID uuid = PlayerDatabase.GetPlayerIdByName(args[0]);

        for (int i = 1; i < args.length; i++) {
            path += args[i] + "/";
        }

        sender.sendMessage(getPlayerStat(uuid, "world", path));

        return false;
    }

    @Override
    public List<String> onTabComplete(CommandSender sender, Command cmd, String label, String[] args) {
        List<String> list = new ArrayList<>();
        if (!(sender instanceof Player)) {
            return null;
        }
        Player send = (Player) sender;
        JSONObject obj = getPlayerJSON(send.getWorld().getName(), send.getUniqueId());

        try {
            // First argument is player list
            if (args.length == 1) {
                for (Player p : Bukkit.getOnlinePlayers()) {
                    if (args[0].equalsIgnoreCase("")) {
                        list.add(p.getName());
                    } else {
                        if (p.getName().toLowerCase().contains(args[0].toLowerCase())) {
                            list.add(p.getName());
                        }
                    }
                }
            } else {
                Set<Map.Entry<String, JsonElement>> entrySet;
                JSONObject looper = obj;
                for (int i = 1; i < args.length; i++) {
                    // Loop through and find out where to get to
                    Object rez;
                    if (i > 2)
                        rez = looper.get(args[i - 1]);
                    else
                        rez = looper.get(args[i]);
                    if (rez instanceof JSONObject)
                        looper = (JSONObject) rez;
                    else
                        break;
                }

                entrySet = looper.entrySet();
                for (Map.Entry<String, JsonElement> entry : entrySet)
                    if (entry.getKey().toLowerCase().contains(args[args.length - 1].toLowerCase()))
                        list.add(entry.getKey());
            }
        } catch (Exception ex) {
            list = null;
        }
        return list;
    }

    public static String getPlayerStat(UUID p, String world, String path) {
        try {
            String[] cat = path.split("/");
            String fin = "";
            JSONObject whole_stats = getPlayerJSON(world, p);
            if (whole_stats == null) return "ERR";

            JSONObject look = (JSONObject) whole_stats.get(cat[0]);
            Object result = null;
            for (int i = 1; i < cat.length; i++) {
                Bukkit.broadcastMessage(cat[i]);
                result = look.get(cat[i]);
                if (result instanceof JSONObject)
                    look = (JSONObject) result;
                else
                    break;
            }

            fin = result.toString();
            return fin;

        } catch (Exception ex) {
            ex.printStackTrace();
            return ex.toString();
        }
    }

    public static JSONObject getPlayerJSON(String worldName, UUID playerUUID) {
        JSONObject playerJSON = new JSONObject();
        if (new File(worldName).exists()) {
            // Read from the world's file
            File stats = new File(worldName + File.separator + "stats" + File.separator + playerUUID.toString() + ".json");
            if (stats.exists()) {
                // If we find the player stats file
                // Start reading the file into a string
                // Parse the file to json
                try {
                    String fileData = new String(Files.readAllBytes(Paths.get(stats.getPath()))); // read from file
                    JSONParser parser = new JSONParser();
                    playerJSON = (JSONObject) parser.parse(fileData); // parse the object
                } catch (Exception ex) {
                    return null;
                }

                return playerJSON;
            }
            return null;
        } else {
            return null;
        }
    }

}
```java