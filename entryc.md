# `entryc`, `entryc2`, `entryc4`, `entryc8`

`preamble` `key-word` since `v1.0.0`

Can only be defined in `main preamble`.

## Behaviour

Outputs how many `entries` are in a resulting output file.

### Example

```.format
entryc
buffs4_4 ; vertex.x vertex.y vertex.z
buffs4_4 ; normal.x normal.y normal.z
buffs4_4 ; indice.0 indice.1 indices.2
```
Suppose processed mesh has 6 vertices and 4 indices. `entryc` `key-word` will produce value of: 6+6+4 = 16.