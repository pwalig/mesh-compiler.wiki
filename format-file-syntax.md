# Format file syntax

You are reading format file syntax page for versions 2.0.0+. There have been some changes compared to version 1.0.0 - 1.1.1 that make this page no longer compatible with older version. For older versions see: [[format file syntax v1.0.0]] or [[format file syntax v1.1.x]]

# File structure

Format file consists of `unit` definitions.  
Each `unit` consists of `name`, `preamble` and `buffers` surrounded with `begin` and `end` keywords.  
``` .format
begin name
preamble
buffer
buffer
buffer
end
```
Right after `begin` `key-word`, in the same line, `name` is specified. Next line always describes the `preamble` rest describe `buffers` 1 line - 1 `buffer`. `End` signifies the end of `unit` definition, it must be in a separate line right after last `buffer` definition.

Each `buffer` has it's own `preamble` and `field` definitions. `Buffer preamble` must be entirely described before any of the `field` definitions. They cannot be mixed up.

Example format file structure is as follows: 
``` .format
begin unit1
preamble
buffer_preamble field field field
buffer_preamble field field
buffer_preamble field field field field
end

begin unit2
preamble
buffer_preamble field 
buffer_preamble field field field
buffer_preamble field field field
end
```

## File units and helper units

There are two types of units:
*  `file units`
*  `helper units`

`Helper units` are exactly as described in previous paragraph. They can be referenced by other `helper` and `file units` multiple times, allowing to avoid repeating definitions in .format file.

`File units` determine the structure of the output file(s). `File units` must be named `file` and require output file name specification after the name ("`file`").

Example `file unit` structure is as follows:
``` .format
begin file file_name.out
preamble
buffer_preamble field field field
buffer_preamble field field
buffer_preamble field field field field
end
```

# Preambles
Preambles can be constructed form a set of `key-words`, `constants` and `unit names`.  
Each `key-word` determines one (or more) `value` that will be written to the output file in a binary form.  
Functionality of `key-words` depends on weather they describe `buffer_preamble` or main `preamble`.  
Available `key-words`:
  * [`buffu`](https://github.com/pwalig/mesh-compiler/wiki/buffc) - buffers per unit
  * [`buffs`](https://github.com/pwalig/mesh-compiler/wiki/buffs) - buffer(s) size(s)
  * [`entryu`](https://github.com/pwalig/mesh-compiler/wiki/entrya) - entries per unit
  * [`entryb`](https://github.com/pwalig/mesh-compiler/wiki/entryc) - entries per buffer
  * [`entrys`](https://github.com/pwalig/mesh-compiler/wiki/entrys) - entry size(s)
  * [`fieldu`](https://github.com/pwalig/mesh-compiler/wiki/fielda) - fields per unit
  * [`fieldb`](https://github.com/pwalig/mesh-compiler/wiki/fielde) - fields per buffer
  * [`fielde`](https://github.com/pwalig/mesh-compiler/wiki/fieldc) - fields per entry
  * [`fields`](https://github.com/pwalig/mesh-compiler/wiki/fields) - field(s) sizes(s)

`Values` will be written to the output file in the same order as their corresponding `key-words` are written in `.format` file.

For information on what `values` exactly each of the `key-words` will write to the output file visit dedicated pages.

## Size and counting base
Additionally `key-words` might have attached `size` and `counting base` specification: eg. `buffc2` or `buffs4_4`.  
`size` determines on how many bytes should the `value` be written. `counting base` allows to reduce the `value` - `value` will be divided by `counting base`. `counting base` is only applicable to `size values` ( the ones ending with `s` eg. `buffs` )

Available `size`s and `counting base`s are: `1`, `2`, `4` and `8`.

By default (if not explicitly specified) `size` and `counting base` are set to 4.  
You cannot specify `counting base` without specifying `size`. For example `buffs_4` will return unknown statement error.

# Constants <sub><sup>since v1.1.0<sup/><sub/>
Constants might be declared anywhere in the `.format` file. They allow for writing arbitrary values to the output file.  
Available `constant value types`:
  * `char` - 1 byte character
  * `short`, `int2` - 2 byte integer
  * `int`, `int4` - 4 byte integer
  * `long`, `int8` - 8 byte integer
  * `ushort`, `unsigned_short`, `uint2`, `unsigned_int2` - 2 byte unsigned integer
  * `uint`, `unsigned_int`, `uint4`, `unsigned_int4` - 4 byte unsigned integer
  * `ulong`, `unsigned_long`, `uint8`, `unsigned_int8` - 8 byte unsigned integer
  * `f`, `float` - 4 byte floating point
  * `double` - 8 byte floating point
  * `float8` - 8 byte floating point <sub><sup>since v1.1.1<sup/><sub/>
  * `long_double` - 8 or 16 byte (depending on compiler) floating point
  * `float16` - 8 or 16 byte (depending on compiler) floating point <sub><sup>since v1.1.1<sup/><sub/>

`constant value type` must be followed by `:` and a value (eg. `uint:213` - constant value of 213, `float:0.125` - constant value of 0.125, or `char:a` - character 'a').

`constants` will be written to the output file exactly as defined and in same order as defined. If defined in `preamble` they will be written only once. If defined as `field` they will be repeated according to [`field counting rules`](https://github.com/pwalig/mesh-compiler/wiki/field-counting-rules) (depending on other `fields` declared as `variable types`)

# Fields
Field definition consists of a `type` indicator and `value` or `suffix`. `type` can be either a `variable type` or a `constant type` (only 4 byte `constants` are supported)  
Available `types`:
* `variable types`:
  * `i`, `indice` - indice
  * `v`, `vertex` - vertex
  * `n`, `normal` - normal
  * `t`, `tangent` - tangent
  * `b`, `bitangent` - bitangent
  * `tex_coord` - texture coordinate / uv set 0
  * `uv0` - uv set 0
  * `uv1` - uv set 1
  * `uv2` - uv set 2
  * `uv3` - uv set 3
  * `uv4` - uv set 3
  * `uv5` - uv set 5
  * `uv6` - uv set 6
  * `uv7` - uv set 7
  * `vertex_color0` - vertex color 0 <sub><sup>since v1.1.0<sup/><sub/>
  * `vertex_color1` - vertex color 1 <sub><sup>since v1.1.0<sup/><sub/>
  * `vertex_color2` - vertex color 2 <sub><sup>since v1.1.0<sup/><sub/>
  * `vertex_color3` - vertex color 3 <sub><sup>since v1.1.0<sup/><sub/>
  * `vertex_color4` - vertex color 4 <sub><sup>since v1.1.0<sup/><sub/>
  * `vertex_color5` - vertex color 5 <sub><sup>since v1.1.0<sup/><sub/>
  * `vertex_color6` - vertex color 6 <sub><sup>since v1.1.0<sup/><sub/>
  * `vertex_color7` - vertex color 7 <sub><sup>since v1.1.0<sup/><sub/>
* `constant value types`:
  * `int`, `int4` - 4 byte integer <sub><sup>since v1.1.0<sup/><sub/>
  * `uint`, `unsigned_int`, `uint4`, `unsigned_int4` - 4 byte unsigned integer <sub><sup>since v1.1.0<sup/><sub/>
  * `f`, `float` - 4 byte floating point

Available `suffixes`:
* `x` - 1st component
* `y` - 2nd component
* `z` - 3rd component
* `0` - 1st component
* `1` - 2nd component
* `2` - 3rd component
* `3` - 4th component
* `r` - 1st component
* `g` - 2nd component
* `b` - 3rd component
* `a` - 4th component
* `u` - 1st component
* `v` - 2nd component
* `w` - 3rd component

`variable type` `field` must be followed by a dot (`.`) and paired with a suffix (eg. `v.x` - x component of a vertex position). `Suffixes` don't have types you can pair any `suffix` with any `variable type` (`n.y`, `n.g`, `n.1` are equivalent - each defines 2nd or y component of normal vector).

`Field` declaration will write many values to output file. How many depends on the mesh that is being processed as well as on declared `variable types`. Read [`field counting rules`](https://github.com/pwalig/mesh-compiler/wiki/field-counting-rules) for more info.

At least one of the `fields` in a `buffer` must be of a `variable type`. `Buffer` with `fields` of only `constants` will return a `buffer of only constants` error. `Buffer` must also not be empty. It ust contain at least one `field` declaration.

# Buffer preamble end specifier <sub><sup>since v1.1.0<sup/><sub/>
Because constants can be declared everywhere, it's not always obvious if they count as defined in `preamble` or as a `field`. For example consider the following:  
```.format

buffs4_4 float:0.5 vertex.x
```
Where does the `float:0.5` belong. In situations like these `constants` are by default assigned to `preamble` definition.  
If you would like to incorporate such constant into `fields` definitions use `buffer preamble end specifier`: `;`. 
```.format

buffs4_4 ; float:0.5 vertex.x
```
In example above `float:0.5` is a `field` definition. `Buffer preamble end specifier` must by separated by whitespace characters.


# Examples
## #1
``` .format

fielde i.0 i.1 i.2
fielde v.x v.y v.z float:1.0
fielde n.x n.y n.z float:0.0
fielde uv0.u uv0.v
fielde t.x b.x n.x t.y b.y n.y t.z b.z n.z
```
File above will produce:
* index list
* list of vertices in homogeneous coordinates
* list of normals in homogeneous coordinates
* list of texture coordinates form texture set 0
* list of inverted TBN matrices in column major storage format

Before each list the amount of values to read will be appended