## Info
This class has been created for different spatial needs ( Selecting a cube around block X for example )  
It will be updated with time.  
  

## Use cases
Selecting a block radius around a player
```java

public static List<Block> SelectAroundPlayer( Player _p, int _amount) {
    return GetBlocksInArea(_p.getLocation(), _amount );
}

```
Then you can loop through all the blocks using a simple for-each
```java
for ( Block block : SelectAroundPlayer(myPlayer, 2) {
    Bukkit.getServer().broadcastMessage(block.getLocation().toString());
}
```

## Code

#### X,Y,Z Selector

```Java
package net.serverloop.ChunkByteCore.diverse;

import org.bukkit.Bukkit;
import org.bukkit.Location;
import org.bukkit.block.Block;
import org.bukkit.util.Vector;

import java.util.ArrayList;
import java.util.List;

public class SpatialManipulation {

    public static List<Block> GetBlocksInArea(Block loc, int size) {
        return GetBlocksInArea(loc.getLocation(), size, false);
    }

    public static List<Block> GetBlocksInArea(Location loc, int size) {
        return GetBlocksInArea(loc, size, false);
    }

    public static List<Block> GetBlocksInArea(Location loc, int size, boolean debug) {
        // Get start location
        Location start = loc.subtract(new Vector(size, size, size));
        Location iterator = start.clone();
        List<Block> list = new ArrayList<Block>();
        int loopsize = size * 2 + 1;
        if ( debug ) {
            Bukkit.broadcastMessage("Size: " + size);
            Bukkit.broadcastMessage("LoopSize: " + loopsize);
        }

        // Iterate through all the blocks in a cubic region of size
        for ( int x = 0; x < loopsize; x++ ) {
            iterator.setX(start.getX() + x);
            for ( int y = 0; y < loopsize; y++ ) {
                iterator.setY(start.getY() + y);
                for ( int z = 0; z < loopsize; z++ ) {
                    if ( debug )
                        Bukkit.broadcastMessage("X:" + x + "\nY: " + y + "\nZ: " + z);
                    iterator.setZ(start.getZ() + z);
                    Block selected = loc.getWorld().getBlockAt(iterator); // Get the block at location
                    list.add(selected); // Add the block to the list
                    if ( debug )
                        Bukkit.broadcastMessage("Selected: " + selected);
                }
                iterator.setZ(start.getZ()); // Reset the iterator's Z coordinate
            }
            iterator.setY(start.getY()); // Reset the iterator's Y coordinate
        }

        // Return the list
        return list;
    }

}
```

#### X, Z Selector
```java
public static List<Block> GetBlocksXZ(Location loc, int size, boolean debug) {
    // Get start location
    Location start = loc.subtract(new Vector(size, 0, size));
    Location iterator = start.clone();
    List<Block> list = new ArrayList<Block>();
    int loopsize = size * 2 + 1;
    if ( debug ) {
        Bukkit.broadcastMessage("Size: " + size);
        Bukkit.broadcastMessage("LoopSize: " + loopsize);
    }

    // Iterate through all the blocks in a cubic region of size
    for ( int x = 0; x < loopsize; x++ ) {
        iterator.setX(start.getX() + x);
        for ( int z = 0; z < loopsize; z++ ) {
        if ( debug )
            Bukkit.broadcastMessage("X:" + x + "\nZ: " + z);
        iterator.setZ(start.getZ() + z);
        Block selected = loc.getWorld().getBlockAt(iterator); // Get the block at location
            list.add(selected); // Add the block to the list
            if ( debug )
                Bukkit.broadcastMessage("Selected: " + selected);
            iterator.setZ(start.getZ()); // Reset the iterator's Z coordinate
        }
        iterator.setY(start.getY()); // Reset the iterator's Y coordinate
    }

    // Return the list
    return list;
}
```