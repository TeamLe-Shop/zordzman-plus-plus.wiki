These are just some ideas for the Zordzman Level Format and how the server and client communicate elements of a level and level changes.

Zordzman levels, currently, look something like this:

Name    | Description      | Position | Size
--------|------------------|----------|-----
Width   | Width of level   | 0x0000   | 1
Height  | Height of level  | 0x0001   | 1
Spawn X | X Spawn position divided by 32 | 0x0002 | 1
Spawn Y | Y Spawn position divided by 32 | 0x0003 | 1
Tile Data | Tile data, each byte corresponds to a tile ID | 0x0004 | 0-65536

So far, this only supports basic storage of tile data, level dimensions and spawn position specification.

# Format

## Entities

Zordzman uses ECS (Entity-component-system) for entities, which means the levels themselves can define complex custom entities.

The entities should be considered a separate part of the level, Only the server needs to know about them, not the client. For the client, the level format will pretty much remain the same.

Each entity must store _all_ component data, so the server can create the entities at load time.

## Event scripting

Event scripting allows tiles and entities to change on events through a script. A possible candidate for the language to be used is Lua, because Python doesn't real. :8ball:

This, however, opens up the possibility of malicious code being ran by the server.

Again, the client does not need to know about the event scripting.

## Resource packages

Levels may want to use custom packages if the creator wants to display new graphics in the level. We could either embed the package in the level (much easier to deal with when sending it over to the client), or have a path name in the level point to the used resource package (all the resources + level does not need to be resent to the client for a minor change).

# Communication

The server currently sends an MD-5 hash of the level to the client, and the client searches through it's level directory for a file named that same hash. Clients can request the current map from the server if the server allows such actions. As of now there is no functionality to prevent subsequent requests for the map which could congest the network. The server, however, can choose to not handle map requests.

Here is a table representing what the client does and does not need sent to it:

| Data       | Yes/No |
|------------|--------|
| Tile Data  | Yes    |
| Resources  | Yes    |
| Entities   | No     |
| Scripts    | No     |