#### ItemStacks
These hold the information for an itemstack, some of the information it hold is ( Material, Amount, ItemMeta ), these are mainly what we are looking for when creating an ItemStack.  
  
#### ItemMeta
Hold all the information about an item, name, localized name, enchantments, durability, etc.. There are also other kind of ItemMeta for example ( CrossBow, Trident, Arrow, etc.. ), these have special properties that not all the items in game have, so they need their own class that extends ItemMeta.  
  
## Creating Items
To create an ItemStack with an amount of 32 of diamonds, we will have to run the code bellow  
```java
// The amount is optional, if you don't set it it will default to 1
ItemStack diamond = new ItemStack( Material.DIAMOND, 32 ); 
```  

## Customization
Now if we want to customize it we will have to change the item meta!  
  
```java
public static ItemStack GenerateCoolSword() {
    ItemStack sword = new ItemStack( Material.DIAMOND_SWORD, 1 ); // creating the sword stack
    ItemMeta meta = sword.getItemMeta(); // This will copy/clone the pre-generated item meta from the sword
    meta.setDisplayName(ChatColor.GREEN + "Cool sword"); // Creating the custom name
    meta.addEnchantment(Enchantment.DAMAGE_ALL, 5); // Adding sharpness 5
    List<String> lore = new ArrayList<String>(); // Initializing the lore variable
    lore.add("Some lore"); // adding a line to the lore
    meta.setLore(lore); // setting the lore

    item.setMeta(meta); // Applying the new meta DO NOT FORGET!!!
    return item;
}
```







