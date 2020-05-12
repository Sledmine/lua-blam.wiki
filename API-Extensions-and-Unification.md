
# Naming conventions

All the functions provided by LuaBlam are in lower camel case:

```lua
blam.uiWidgetDefinition(tagAddress)
```

**Except** by the ones that are part of the unified, expanded API functions for Chimera and SAPP, these ones are using lower snake case:

```lua
get_tag_path(31868138)

get_tag_id('vehi', 'vehicles\\ghost\\ghost_mp')
```

# Expanded API functions

LuaBlam raise a few global util functions available for Chimera and SAPP after importing the library:

**WARNING!!:** These functions will be available globally **AFTER** importing LuaBlam, be careful if you need to override/implement them.

Get tag id by tag type and tag path.
```lua
-- Return the id of a tag given tag type and tag path
function get_tag_id(type, path)
	local global_tag_address = get_tag(type, path)
    if (global_tag_address and global_tag_address ~= 0) then
        local tag_id = global_tag_address + 0xC
        return read_dword(tag_id)
    end
    return nil
end

-- Usage example:
local ghostTagId = get_tag_id('vehi', 'vehicles\\ghost\\ghost_mp')
console_out(ghostTagId) -- 37464893

```

Get tag path by giving tag id.

```lua
-- Return the path of a tag given id.
function get_tag_path(tagId)
	local tag_string_path_address = read_dword(get_tag(tagId) + 0x10)
    return read_string(tag_string_path_address)
end

-- Usage example:
local ghostTagPath = get_tag_path(37464893)
console_out(ghostTagPath) -- 'vehicles\\ghost\\ghost_mp'
```

Get tag type given tag id.

```lua
-- Return the tag type/class in blam format
function get_tag_type(tagId)
    local type = ''
    for i = 0, 3 do
        type = type .. string.char(read_char(get_tag(tagId) + i))
    end
    return type:reverse()
end

-- Usage example:
local ghostTagType = get_tag_type(37464893)
console_out(ghostTagType) -- vehi
```

Get total tags count in the current map:
```lua
-- Return the count of tags in the map
function get_tags_count()
    return read_word(0x4044000C)
end

-- Usage example:
local tagsCount = get_tags_count()
console_out(tagsCount) -- 1367
```

**NOTE**: Please use blam tag types like "weap", "bipd", "vehi", etc.
Chimera provides support for full tag type name but SAPP doesn't.
LuaBlam will add compatibility for full tag types in future versions.


# Unified API functions

LuaBlam provides compatibility between the Chimera and SAPP bringing some of the API functions from Chimera into SAPP.

Chimera uses more accurate names for functions that i personally like, so LuaBlam only adds compatibility from Chimera functions to SAPP functions.

**WARNING!!:** Just like the extended ones, these functions will be available globally **AFTER** importing LuaBlam, they are only be loaded if SAPP was detected at importing the library.

```lua
-- Same parameter order and names as the ones in Chimera 572/581
function get_tag(typeOrTagId, path)
    if (not path) then
        return lookup_tag(typeOrTagId)
    else
        return lookup_tag(typeOrTagId, path)
    end
end

function execute_script(command)
    execute_command(command)
end

function get_object(objectId)
    if (objectId) then
        local object_memory = get_object_memory(objectId)
        if (object_memory ~= 0) then
            return object_memory
        end
    end
    return nil
end

function delete_object(objectId)
    destroy_object(objectId)
end

function console_out(message)
    print(message)
end
```

### At last but not least checkout the API references for SAPP and Chimera down here!

[Halo Is Imaginary - SAPP Documentation 2.5](http://halo.isimaginary.com/SAPP%20Documentation%20Revision%202.5.pdf)

[Google Docs - Chimera 572 Documentation](https://docs.google.com/document/d/1F3Q0blvHPgc7VfLJmhATIJrWZ0gMQ_KenkMsOQ7KKS0/edit)