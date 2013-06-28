## Version One

This version is designed to be as simple as possible, while still providing a solid feature set.
Tiles are zero indexed, with -1 meaning transparent.
All tiles share the same tileset, which is loaded separately and not referenced in the map file.
This version is stored in plain text format.

#### File Format Specification

The map files are layed out like this:

```
[metadata]
[data blob]
```

The metadata is a single line of non-negative, space delimited integers.
The metadata contains:

* width of the map (in tiles)
* height of the map (in tiles)
* the number of layers

The data blob contains the actual tile data. These are plain text integers delimited by whitespace.
The data is read in this order:

* bottom layer
* left most column of the layer
* top most tile of a column

-------------------------

## Version Two

This version is designed to be as robust as possible, while still being easy to understand.
Tiles are zero indexed, with -1 meaning transparent.
Each layer has its own tileset, with the file name stored in the map file.
This version is stored mostly in binary format.

#### File Format

The files are layed out like this:

```
[metadata]
[tilesets]
[data blob]
```

The metadata is a single line of non-negative integers.
The metadata contains:

* Tile width
* Tile height
* width of the map (in tiles)
* height of the map (in tiles)
* the number of layers

The tilesets are a list of plain text filenames terminated by semicolons.

The data blob contains the actual tile data. These are binary integers.
The data is read in this order:

* bottom layer
* left most column of the layer
* top most tile of a column

## Version Three

Version three is similar to version two, except that the tilesets are stored in the map file instead of their names. This however, is not yet a priority. This format could be achieved by "baking" a final map file, which would also include collision and flag information.

## Possible Tool Pipeline

The various different versions outlined above are only drafts of the map system. For a complete pipeline, a lot more work is needed, including a definitive specification for the baked and unbaked map file formats, and other editor components such as lua scripting and brush scripts.