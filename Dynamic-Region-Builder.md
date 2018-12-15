# Region Builder

Region builder can be used to dynamically modify maps.


**Key**
* Tile (1x1 square)
* Chunk (8x8 tiles)
* Region (8x8 chunks)

## Usage

To use the region builder you'll need to gain access to the [RegionBuilder] class (See [components](components)). You will also need the regionId of the region you are planning on making changes too.

> Dynamic regions are automatically created once the builder has been applied to a region.

Once you have completed region changes call

`builder.build(regionId)`

To apply the changes to the region.

## Set
We can use the `set` methods to apply or change one chunk to another. The single chunk method takes
chunk coordinates: chunkX, chunkY, chunkPlane of the chunk to be replaced. And toChunkX, toChunkY, chunkPlane of the chunk to replace.
`(chunkX, chunkY, chunkPlane, toChunkX, toChunkY, chunkPlane)`

### Single

![single chunk](https://i.imgur.com/olpXNKL.png)

`builder.set(0, 0, 0, 388, 437, 0)`

### Area

You can also set an `area` of chunks by adding width and height parameters

![area of chunks](https://i.imgur.com/T2iyHSj.png)

`builder.set(0, 0, 0, 388, 437, 0, 2, 2)`

### Region

And even an entire `region` of chunks by using the format

`(regionId, toRegionId)`

![region of chunks](https://i.imgur.com/NAa9WLG.png)

`builder.set(0, 12342)`

### Rotation
![rotations](https://i.imgur.com/ca1nI2U.png)

Rotation is an optional paramter of 0-3 used to rotate a chunk in increments of 90 degrees clockwise. The image shows a single chunk and a 2x3 area of chunks with an applied rotation of 0 - 3 respectively.

## Reset
`reset` methods revert the specified chunk(s) to the chunk(s) they are when the region is static.

The reset methods follow the same single, area, region format as `set`
### Single
```
(chunkX, chunkY, chunkPlane)

builder.reset(388, 437, 0)
```
### Area
```
(chunkX, chunkY, chunkPlane, width, height)
builder.reset(388, 437, 0, 2, 2)
```
### Region
```
(regionId)
builder.reset(12342)
```

## Clear
`clear` methods remove the specified chunk(s) leaving them empty
The reset methods follow the same single, area, region format as `set`
### Single
```
(chunkX, chunkY, chunkPlane)

builder.clear(388, 437, 0)
```
### Area
```
(chunkX, chunkY, chunkPlane, width, height)
builder.clear(388, 437, 0, 2, 2)
```
### Region
```
(regionId)
builder.clear(12342)
```
> If an entire region is cleared then the region automatically is returned to a static region.
