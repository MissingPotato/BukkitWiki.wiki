## Sounds

Play sound has 4 parameters baked into it  
* `Location` - Where the sound will be played at
* `Sound` - What sound to play
* `Volume` - How loud it will be range ( 0f - ?f ) Range is in blocks, so it can go really far.
* `Pitch` - Pitch is controlled by a float value with a range of ( 0.5f - 2.0f ) 1.0f is normal  
  
`aWorld.playSound(Locationm, Sound, Volume, Pitch);`

#### Example:
```java
aWorld.playSound(location, Sound.BLOCK_BUBBLE_COLUMN_WHIRLPOOL_AMBIENT, 1F, 0.1F);
```

  
  
  