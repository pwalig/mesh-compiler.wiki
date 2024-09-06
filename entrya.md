# `entrya`, `entrya2`, `entrya4`, `entrya8`

`preamble` `key-word` since `v1.0.0`

Can only be defined in `main preamble`.

`entries` in file.

## Behaviour

Outputs how many `entries` in total are in a resulting output file.

### Example

```.format
entrya
buffs4_4 ; vertex.x vertex.y vertex.z
buffs4_4 ; normal.x normal.y normal.z
buffs4_4 ; indice.0 indice.1 indices.2
```
Suppose processed mesh has 12 vertices and 6 indices. `entrya` `key-word` will produce value of: 12+12+6 = 30.