## Sounds

Play sound has 4 parameters baked into it  
* `Location` - **new Location( world, x, y, z)**  
* `Sound` - **Sound.X** ( ex: Sound.SPELL_WITCH )  
* `Volume` - **[0f - ?f]** Range is in blocks, so it can as far as you'd like.  
* `Pitch` - **[0.5f - 2.0f]** 1.0f is normal  
  
`aWorld.playSound(Locationm, Sound, Volume, Pitch);`  

#### Example:
```java
aWorld.playSound(location, Sound.BLOCK_BUBBLE_COLUMN_WHIRLPOOL_AMBIENT, 1F, 0.1F);
```

  
  
  