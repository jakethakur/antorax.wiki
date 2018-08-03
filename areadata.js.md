Areadata consists of a global variable (**Areas**), an object containing an object for each area in the game.

An area in Antorax is a place that is loaded in when you use an areaTeleport.

Examples of areas are:
* Fishers' Valley
* Eaglecrest Logging Camp
* The Nilbog

The following article will outline the properties can (and somethimes must) be assigned to an area's object.

## data

**data** contains the information displayed when an area is entered.

```javascript
data: {
	name: "Fishers' Valley",
	level: "Level 1 - 5",
	territory: "Neutral territory",
},
```

All of these properties within data **must exist**, however if you do not want them to exist then an empty string may be used:

```javascript
data: {
	name: "Treefeller's Tavern",
	level: "",
	territory: "",
},
```

## mapData

**mapData** contains all of the information regarding the tilemap of the area.

In Antorax, we refer to the single image containing every tile for an area as a **tileset**, and how this looks ingame as the **tilemap** or the **ingame map**.

There is a separate tileset for each area. When you move to a new area, the previous tileset is unloaded and the new one is loaded in. This sometimes results in a lot of overlap between tilesetss (e.g: The Nilbog and Eaglecrest Logging Camp both contain the same grass and water tile images), however this is most efficient for making the 

For making an area's tileset, I use:
* [make8bitart](https://make8bitart.com) for drawing the tiles
* [stitches](http://draeton.github.io/stitches/) to append them into a tileset (I make parts of the tilemap vertically first, then horizontally append these vertical components)
* [tiled](https://www.mapeditor.org/) for making the ingame map from the tileset (orthogonal mode)

When you export your tiled tilemap, you are given a javascript file. The "data" property (or properties, if you have multiple layers) contains an array of each of the tiles for each given position. This is moved to the areaData "layers" property (see below).

A tile is represented as a number. 1 is the first tile in the tilemap, 2 is the second (reading like a book), and so on. This is how areadata expects the tiles as well for the properties below.

Note that 60x60 sections of whitespace and transparency in the tileset are their own tiles as well.

```javascript
// example mapData
mapData: {
	cols: 43,
	rows: 10,
	tsize: 60,
	tilesPerRow: 7,
	waterTiles: [],
	pathTiles: [],
	layers: [],
		[],
	],
},
```

#### Mandatory properties (these properties should exist and be set to a value)
* **cols** is the number of columns in the tilemap.
* **rows** is the number of rows in the tilemap.
* **tsize** is the size of every tile. In Antorax we use 60px*60px tiles. Larger tiles are broken up into smaller ones of this size, and each referred to separately (see later).
* **tilesPerRow** is the maximum number of tiles per row on the tileset. So if the tileset was 660px in width, this value would be 11 (because the maximum number of tiles per row is 660 / 60).
* **layers** is an array of arrays, where each of those arrays contains all of the tiles of the tilemap, in order. The zeroth array contains the tiles for the zeroth layer; the first array contains the tiles for the first layer; and so on. Currently we just use one layer of tiles for the tilemap.

If your tilemap isn't working in game, it is likely due to one of the above values being incorrectly set.

#### Optional properties (these properties do not have to exist)
* **solidTiles** is an array containing the tile numbers that are unpassable (the player's feet cannot walk through them).
* **waterTiles** is an array containing the tile numbers that act as water (slow the player when their feet touch it, and give them the "Swimming" debuff). Only the full water tiles are counted on this - water edge tiles are not generally included in this array.
* **mudTiles** is an array containing the tile numbers that act as mud. This currently works the same as waterTiles, except the "Stuck in the mud" debuff is given instead (which mechanically works the same as swimming anyway).
* **pathTiles** is an array containing the tile numbers that act as paths. This currently does nothing, but will speed up the player by a small amount in the future.

To find any tile number, open the tileset and count as if you are reading a book until you reach the tile you want. Make sure to count 60x60 sections of whitespace/transparency as their own tile, and to treat larger tiles (e.g: 120x120) as their composite tiles (e.g: four 60x60 tiles).

Example solidTiles property:

```javascript
solidTiles: [1, 10, 19, 28, 37, 46],
```

Example layers property:

```javascript
layers: [
	[2, 3, 3, 3, 3, 3, 3, 3, 3, 3, 2, 2, 5, 3, 3, 3, 3, 3, 3, 3, 3, 3, 5, 5, 1, 1, 1, 1, 1, 1, 1, 1, 1, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 2, 3, 4, 7, 8, 4, 3, 3, 4, 7, 8, 4, 5, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 2, 3, 3, 3, 3, 3, 3, 4, 7, 8, 4, 3, 5, 2, 2, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 5, 5, 3, 3, 3, 3, 3, 3, 3, 3, 3],
],
```