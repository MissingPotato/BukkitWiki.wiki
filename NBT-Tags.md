# NBT Item Tags  
[`Original Tutorial  `](https://bukkit.org/threads/1-11-the-complete-guide-to-item-nbttags-attributes.411448/)  
## Intro
NBT Tags are exclusive to the original minecraft files, there are no bukkit API hooks to NBT data of items `( there are but not exactly, most are deprecated as setMaxHp on players )`  
  
#### What does NMS stand for?  
**N**et.**M**inecraft.**S**erver  
  
## Tutorial  
  
1. Create an ItemStack  
```java
ItemStack item = new ItemStack(material.DIAMOND_PICKAXE, 1); //Creating said ItemStack
```

2. Define the meta of the item  
```java
ItemMeta meta = item.getItemMeta();
meta.setDisplayName("Speed Pick");
meta.setLore(Arrays.asList("Move faster when in hand");

item.setItemMeta(meta); // DO NOT FORGET THIS
```  
  
3. Working with NBT Tags
What I am going to do, is apply an attribute to the item `(as this is the most common case)`, if you wish to add your own NBTtag, you can do so `(To differenciate the item and keep track of it)`.  
[Here's a nice list of attributes](https://minecraft.gamepedia.com/Attribute)  
```java
// This is from the minecraft library.
net.minecraft.server.v1_14_R1.ItemStack nmsStack = CraftItemStack.asNMSCopy(item); // Create a new nmsItemStack



```
