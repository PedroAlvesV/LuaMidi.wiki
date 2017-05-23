## Concepts

**LuaMidi ♫** is an attempt to abstract the MIDI format (more precisely, the Standard MIDI Format) and offer the user a object-oriented-like control of its events. The API is as clearer and complete as (I could make) possible.

## Installation

To install LuaMidi, use [LuaRocks](https://github.com/luarocks/luarocks):

```
$ luarocks install luamidi
```

## Usage

Initially, it must import the main module:

```lua
local LuaMidi = require ('LuaMidi')
```

Once it's been done, all classes are available.  
Here is an example of how to write the C Major Scale:

```lua
local LuaMidi = require ('LuaMidi')
local Track = LuaMidi.Track
local NoteEvent = LuaMidi.NoteEvent
local Writer = LuaMidi.Writer

-- Creates Track instance
local track = Track.new()

-- Table with notes as strings (must specify octave)
local notes = {'C3', 'D3', 'E3', 'F3', 'G3', 'A3', 'B3', 'C4'}

-- Adds notes to Track
track:add_events(NoteEvent.new({pitch = notes, sequential = true}))

-- Creates Writer passing Track
local writer = Writer.new(track)

-- Writes MIDI file called "C Major Scale.mid"
writer:save_MIDI('C Major Scale')
```

Even though the above example creates a working MIDI file, it's encouragable to add some metadata to MIDI files. A more complete version of this code can be found here: [src/c_major_scale.lua](https://github.com/PedroAlvesV/LuaMidi/tree/master/src/c_major_scale.lua)

This short script works over the basics of LuaMidi. Initially, it creates a `Track` object. Then, it creates an array(`notes`) with the notes as strings. After that, it adds this array to a new `NoteEvent`, also passing `true` as `sequential` field to indicate the notes won't be played at the same time. Once the track is ready, it creates a `Writer` object passing the track as parameter. With all tracks' data, the `Writer` can produce a working MIDI file.

You can check the complete documentation at [the wiki](https://github.com/PedroAlvesV/LuaMidi/wiki).
