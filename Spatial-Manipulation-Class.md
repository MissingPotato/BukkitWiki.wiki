## Info
This class has been created for different spatial needs ( Selecting a cube around block X for example )  
It will be updated with time.  
  
  
```java
List<Block> aroundPlayer = GetBlocksInCube(player.getLocation(), 3, 3, 3); // This will select 3 blocks in any direction from the player's position, a 6x6x6 cube.
```
  
  
```java
public static List<Block> GetBlocksInCube(Location middle, int _x, int _y, int _z) {
    List<Block> selectedBlocks = new ArrayList<>();

    Location iterator = middle.clone();
    iterator.subtract(new Vector(_x, _y, _z));
    Location reset_point = iterator.clone();

    // LoopSize
    int loopsizeX = _x * 2 + 1,
        loopsizeY = _y * 2 + 1,
        loopsizeZ = _z * 2 + 1;

    for ( int x = 0; x < loopsizeX; x++ ) {
        iterator.setX(reset_point.getX() + x );
        for ( int y = 0; y < loopsizeY; y++ ) {
            iterator.setY(reset_point.getY() + y );
            for ( int z = 0; z < loopsizeZ; z++ ) {
                iterator.setZ(reset_point.getZ() + z );
                Block sel = middle.getWorld().getBlockAt(iterator);
                selectedBlocks.add(sel);
            }
            iterator.setZ(reset_point.getZ());
        }
        iterator.setY(reset_point.getY());
    }

    return selectedBlocks;
}
```