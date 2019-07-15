### Player heads

## Intro
Player heads have changed a lot since the date they were added on, this page is going to be talking about skulls/heads from version `1.14`, if something doesn't work it means it's outdated, please open up an issue if so.

## Getting a player's head
Getting an individual player's head is super easy, it uses the same logic as itemMeta:
```java
    public static ItemStack getPlayerHead(String uuid) {
        ItemStack head = new ItemStack(Material.PLAYER_HEAD, 1); // Generate the initial ItemStack
        SkullMeta meta = (SkullMeta) head.getItemMeta(); // Notice how this has to be cast to a SkullMeta object

        meta.setOwningPlayer(Bukkit.getOfflinePlayer(UUID.fromString(uuid))); // Set the uuid of the player
        // You can ping the mojang API for offline players
        // https://api.mojang.com/users/profiles/minecraft/USERNAME
        head.setItemMeta(meta); // Apply the meta to the actual stack

        return head; // Return the ItemStack
    }
```

## Getting a player head with a custome texture
This one is a bit harder since they kind of removed the feature a couple versions ago ( from spigot ) now we have to manipulate "raw" minecraft libraries and not spigot ones
```java
    public static ItemStack createSkull(String texture) {
        // Initializing our head's ItemStack
        ItemStack head = new ItemStack(Material.PLAYER_HEAD, 1);
        // If we haven't specified a texture ( for some reason ) just return an empty head
        if ( texture.isEmpty() ) return head;

        // Get the head's meta by casting Head's meta to a SkullMeta
        SkullMeta meta = (SkullMeta) head.getItemMeta();
        // Generate a GameProfile with a random UUID
        GameProfile profile = new GameProfile(UUID.randomUUID(), null);

        // Get the profile's proprieties
        profile.getProperties().put("textures", new Property("textures", texture));

        // We have to surround by try/catch
        try {
            // We do a little bit of trickery over here.
            Field profileField = meta.getClass().getDeclaredField("profile");
            profileField.setAccessible(true);
            profileField.set(meta, profile);
        } catch (Exception ex ) {
            // The worst case scenario, just put an error in the console
            Bukkit.getLogger().severe(ex.toString());
        }

        // We apply the meta to the head
        head.setItemMeta(meta);
        return head;
    }
```