Level Format & Communication
============================

Some ideas for the new level format.

Zordzman levels can be made up of multiple sub-levels that can each use their own unique set of resources (contained in a resource package).
Since it's easier to separate sub-levels and resource packages into different files, we will store everything in a tape archive.

When loading a level (done by the server), it will need to know the following:

- Where to spawn new players (sub-level, position)

And when loading a sub-level, it needs to know the following:

- The object/tile data on that map (grass, scenery, rocks etc.)
- Entity data (components)
- What resources to use

## Hierarchy

```
examplelevel.tar
  |
  + -- level_info
  |
  + -- sublevels/
  |      |
  |      + -- sublevel1
  |      |
  |      + -- sublevel2
  |
  + -- resources/
  |      |
  |      + -- snow.tar
  |      |
  |      + -- desert.tar
  |
  + -- script.lua
```

### Level Info

A `level_info` file in JSON format :8ball: will describe the information needed when loading a Zordzman level.

```json
{
    "start": {
       "level": "spawn",
       "x": 4,
       "y": 0
    }
}
```

Levels referenced by name are prepended with 'sublevels/', so "spawn" would refer to "sublevels/spawn" within the
archive.

### Resources Directory

This directory will contain all resource packages that may be used by the sublevels.

### Lua Script

This Lua script's event handlers are called upon certain events in the game simulation.

## SubLevel Format

As of now, sublevel data is stored as individual tiles, with a 4 byte header describing spawn position and dimensions.
I suggest we instead use objects which are then expanded to tiles at runtime, with the following format:

| Name      | Size    | Description                                  |
|-----------|---------|----------------------------------------------|
| Object ID | 2 bytes | The ID of the object, integer.               |
| Extra     | 2 bytes | Extra data, could be dimensions              |
