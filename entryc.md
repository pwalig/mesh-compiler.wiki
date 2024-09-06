# `entryc`, `entryc2`, `entryc4`, `entryc8`

`preamble` `key-word` since `v1.0.0`

## Behaviour in `main preamble`.

Outputs how many `entries` are in each of the buffers in a resulting output file.

### Example

```.format
entryc
buffs4_4 ; vertex.x vertex.y vertex.z
buffs4_4 ; normal.x normal.y normal.z
buffs4_4 ; indice.0 indice.1 indices.2
```
Suppose processed mesh has 6 vertices and 4 indices. `entryc` `key-word` will produce following values: 6, 6, 4.