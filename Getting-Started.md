# Welcome to the LuaBlam wiki!

# Installing LuaBlam

To install lua-blam by yourself you have some options to follow in order to keep lua-blam updated.

First clone this repository in a folder of your preference and then change to the "lua-blam" folder.

```bash
git clone https://github.com/Sledmine/lua-blam
cd lua-blam
```

Yo can directly copy the "lua-blam.lua" library into your "Halo Custom Edition\lua" folder an that would be enough to implement the library in your scripts.

```bash
# On Linux
cp lua-blam.lua "Our Halo Custom Edition Path\lua"

or

# On Windows
copy lua-blam.lua "Our Halo Custom Edition Path\lua"
```

Anyway the objective of this is to keep the library updated as possible so to provide a faster way to pull changes directly in our Halo Custom Edition path we can make a symbolic link from our library to our Halo Custom Edition library folder:

```bash
mklink "Our repository path\lua-blam\lua-blam.lua" "Our Halo Custom Edition Path\lua\lua-blam.lua"
```

# Installing LuaBlam with Mercury (NOT WORKING DUE TO MERCURY TEMP SHUTDOWN)

You can install LuaBlam into Halo Custom Edition using [Mercury - Package Manager](https://github.com/Sledmine/Mercury).<br>

```
mercury install luablam
```

**WARNING!!!**: LuaBlam package from **Mercury** repository is minified, if you want to look at source code comments and readable sentences you need to use the files from this branch.

Use the line above to download and install it from the **Mercury** repository.

We really recommend you to use **Mercury** to install it, otherwise you can download the "lua-blam.lua" library from this repository and move it in to "Halo Custom Edition\lua".

# Implementing LuaBlam

You can implement lua-blam in your script by just adding this line:

```lua
local blam = require 'lua-blam'
```

Here is an example of how you can get and set data of an object, this example shows how to make the current player biped invisible.

```lua

-- Import libraries into your script
local blam = require 'lua-blam'

clua_version = 2.042 -- Set API version

-- Execute code 30 times every second
function onTick()

    -- Get local player biped
    local playerAddress = get_dynamic_player()
    local player = blam.biped(playerAddress)

    -- Player exists
    if (player) then

        -- Player pressed flaslight key once
        if (player.flashlightKey) then

            -- Invert player invisible property
            blam.biped(playerAddress, {invisible = not player.invisible})
        end

    end

end

-- Register callback, run function onTick when triggered.
set_callback('tick', 'onTick')

```
