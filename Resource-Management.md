Just some ideas for how resources are managed. Mostly from the client side perspective.


# Spritesheets #####

Spritesheets are nice because it minimises the amount of text binding required for drawing each frame. However spritesheets can be difficult to maintain and use in-code. To alleviate these, two proposals:

 * Have the spritesheet(s) be constructed at build time.
 * Only reference sprites in-code by symbolic name.


## Build-time spritesheets ####

Instead of having a single spritesheet checked in, each source sprite is in its own file. Each file has an accompanying descriptor/metadata file which is used by the build script(s) and resource manager at runtime. This new build script looks at all the sprites (and their metadata) and builds one or more spritesheets from them. It also builds the necessary *stuff* to expose the sprites to the resource manager.

A nice side effect of having sprites checked in as their own file is that it helps keep change history clean.

This requires somewhat significant changes to the build procedure. I imagine this would be implemented as a CMake custom command which calls out to some other script. This script would need to be portable, easy to maintain and with preferably as few external dependencies as possible. It will need to be able to manipulate the individual sprite images into a spritesheet and write some configuration which I imagine will be encoded as JSON.

So of course Python is the only real option here. :8ball:

 * **Cross-platform**: Readily available on all Linuxes by default. Windows and OSX also supported.
 * **Image manipulation**: via [Pillow](https://pypi.python.org/pypi/Pillow/).
 * **Easy to maintain**: Python is EZ amirite? Also, I hear Holiverh is quite familiar with Python.
 * **JSON**: In the standard library.

I imagine the interface to this script would be something trivial like:

```
make-spritesheet <sprite_meta>... --sheet <spritesheet> --output <output>
```

`make-spritesheet` would read all the given sprite metadata files (`<sprite_meta>`) and output an image to `<spritesheet>` and a further metadata file to `<output`>. For the sake of consistency I imagine these sprite metadata files would also be in JSON.

```json
{
    "name": "foo",
    "path": "./foo.png"
}
```

 * `name`: The symbolic name of the sprite as referenced in code.
 * `path`: The path to the sprite image relative to the metadata file.

Admittedly this is an extremely simply use of JSON, but at least by using JSON (or similar) its easy to extend should any additional fields be needed later on. E.g., it might be an idea to have the sprite metadata describe the possible common transformations of the sprite, such as "flip horizontal/vertical".

`make-spritesheet` will need to inspect the dimensions of all the individual sprite images and lay them out efficiently on the spritesheet. I don't know what this algorithm is. Not do I think its amazingly important initially. Of course, `make-spritesheet` must at least ensure that no sprites overlap.

As well as generating the spritesheet, `make-spritesheet` must generate a file which can be read by the resource manager in order to locate sprites on the generated sheet. Assuming JSON once again, the schema would resemble something like: 

```json
{
    "foo": {
        "x": 0,
        "y": 0,
        "width": 50,
        "height": 50
    }
}
```

Where the key for the top-level object is the name of the sprite (as seen above) and the object keyed against it describes its location on the sprite sheet. From this the resource manager should be able to build an object that
the rendering context can use to draw the right sprite.