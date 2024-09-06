# `buffs`, `buffs1` `buffs2`, `buffs4`, `buffs8`, `buffs1_1` `buffs1_2`, `buffs1_4`, `buffs1_8`, `buffs2_1` `buffs2_2`, `buffs2_4`, `buffs2_8`, `buffs4_1` `buffs4_2`, `buffs4_4`, `buffs4_8`, `buffs8_1` `buffs8_2`, `buffs8_4`, `buffs8_8`

`preamble` `key-word` since `v1.0.0`

## Behaviour in `main preamble`.

Outputs sizes (in bytes) of each of the `buffers` in a resulting output file. Does not take into account `buffer preamble` - outputs only the total size of all the `fields`. Size will be divided by 'counting base`.

### Example

```.format
buffs4_2
; vertex.x vertex.y vertex.z
; normal.x normal.y normal.z
; indice.0 indice.1 indices.2
```
Suppose processed mesh has 12 vertices and 6 indices. `buffs4_2` `key-word` will produce following values: 3, 12, 6.

## Behaviour in `buffer preamble`.

Outputs how many `entries` are in the buffer in a resulting output file.

### Example

```.format

buffs ; vertex.x vertex.y vertex.z
buffs ; normal.x normal.y normal.z
buffs ; indice.0 indice.1 indices.2
```
Suppose processed mesh has 12 vertices and 6 indices. `buffs` `key-word` will produce following values: 12 in first 2 `buffers` and 6 in 3rd `buffer`.