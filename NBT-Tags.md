# NBT Item Tags  
[`Original Tutorial  `](https://bukkit.org/threads/1-11-the-complete-guide-to-item-nbttags-attributes.411448/)  
## Intro
NBT Tags are exclusive to the original minecraft files, there are no bukkit API hooks to NBT data of items `( there are but not exactly, most are deprecated as setMaxHp on players )`  
  
#### What does NMS stand for?  
**N**et.**M**inecraft.**S**erver  
  
![](https://github.com/MissingPotato/BukkitWiki/blob/master/images/nbt/image.png?raw=true)
__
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
# [Official Attributes Minecraft Wiki](https://minecraft.gamepedia.com/Attribute)  
```java
// This is from the minecraft library.
net.minecraft.server.v1_14_R1.ItemStack nmsStack = CraftItemStack.asNMSCopy(item); // Create a new nmsItemStack

// Initialize NBTTagCompund called "compound"
NBTTagCompound compound = nmsStack.getTag();
if (compound == null) { // Check if null
    compound = new NBTTagCompound(); // Create a new fresh compound
    nmsStack.setTag(compound); // set the nms's tag to the new compound
}

// This is the list that has all the attributes
NBTTagList modifiers = new NBTTagList(); 
// We create a compound ( an attribute )
NBTTagCompound max_speed = new NBTTagCompound();
// An attribute has to have :
// AttributeName, Name, Amount, Operation, UUIDLeast, UUIDMost
// Slot was optional and can be changed based on the official minecraft wiki
max_speed.set("AttributeName", new NBTTagString("generic.maxHealth"));
max_speed.set("Name", new NBTTagString("generic.maxHealth"));
max_speed.set("Slot", new NBTTagString("chest"));
max_speed.set("Amount", new NBTTagInt(30));
max_speed.set("Operation", new NBTTagInt(0));
// Check the Attribute wiki linked above for more details
// If 2 items have the same least/most UUID then they won't work
// together, if you want stats to stack give the different UUIDs
// Otherwise, you can keep them the same to "nerf" certain items
max_speed.set("UUIDLeast", new NBTTagInt(894654)); 
max_speed.set("UUIDMost", new NBTTagInt(2872));
// We add our modifier(Attribute) to the list of modifiers(Attributes)
modifiers.add(max_speed);

// The compound is the "root" of our NBT data
// we fill the "AttributeModifiers" field with
// our modifier list from above
compound.set("AttributeModifiers", modifiers);

// We apply the compound (NBTData) to our nmsItemStack
nmsStack.setTag(compound);

// We convert the nmsItemStack to a Bukkit ItemStack so that we can use it as usual
item = CraftItemStack.asBukkitCopy(nmsStack); // Use this to give to yourself/others
```
