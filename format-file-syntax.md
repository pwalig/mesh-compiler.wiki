# Format file syntax

# File structure
Format file consists of `preamble` and `buffers`.  
1st line always describes the `preamble` rest describe `buffers` 1 line - 1 `buffer`.  
Each `buffer` has it's own `preamble` and `field` definitions.  
File structure is as follows: 
``` 
preamble  
buffer_preamble field field field  
buffer_preamble field field
buffer_preamble field field field field
```

# Preambles
Preambles can be constructed form a set of `keywords`.  
Each `key-word` determines one `value` that will be written to the output file in a binary form.  
Functionality of `key-words` depends on weather they describe `buffer` preamble or main `preamble`.  
Available `key-words`:
  * `buffc`
  * `buffs`
  * `entrya`
  * `entryc`
  * `entrys`
  * `fielda`
  * `fielde`
  * `fieldc`
  * `fields`

## Size and counting base
Additionally `key-words` might have attached `size` and `counting base` specification: eg. `buffc2` or `buffs4_4`.  
`size` determines on how many bytes should the `value` be written. `counting base` allows to reduce the `value` - `value` will be divided by `counting base`. `counting base` is only applicable to `size values` ( the ones ending with `s` eg. `buffs` )

# Fields
Field definition consists of a `type` indicator and `value` or `suffix`

# Examples
## #1
``` .format

fielde i0 i1 i2
fielde vx vy vz f1.0
fielde nx ny nz f0.0
fielde 0x 0y
fielde tx bx nx ty by ny tz bz nz
```
File above will produce:
* index list
* list of vertices in homogeneous coordinates
* list of normals in homogeneous coordinates
* list of texture coordinates form texture set 0
* list of inverted TBN matrices in column major storage format

Before each list the amount of values to read will be appended