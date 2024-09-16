# `fields`, `fields1` `fields2`, `fields4`, `fields8`, `fields1_1` `fields1_2`, `fields1_4`, `fields1_8`, `fields2_1` `fields2_2`, `fields2_4`, `fields2_8`, `fields4_1` `fields4_2`, `fields4_4`, `fields4_8`, `fields8_1` `fields8_2`, `fields8_4`, `fields8_8`

`preamble` `key-word` since `v1.0.0`

size of single `field`

## Behaviour in `main preamble`.

Outputs sizes (in bytes) of a each of the `fields` of each of the `buffers`. Size will be divided by 'counting base`.

### Example

```.format
fields4_2
; vertex.x vertex.y vertex.z
; uv0.x uv0.y
; indice.0 indice.1 indices.2
```
In the above `fields4_2` `key-word` will produce following values: 4÷2=2, 4÷2=2, 4÷2=2, 4÷2=2, 4÷2=2, 4÷2=2, 4÷2=2, 4÷2=2.

## Behaviour in `buffer preamble`.

Outputs size (in bytes) of each of the `fields` of the `buffer`. Size will be divided by 'counting base`.

### Example

```.format

fields4_2 ; vertex.x vertex.y vertex.z
fields4_4 ; uv0.x uv0.y
fields ; indice.0 indice.1 indices.2
```
In the above `fields` `key-word` will produce following values: 4÷2=2, 4÷2=2, 4÷2=2 in 1st `buffer`, 4÷4=1, 4÷4=1 in 2nd `buffer` and 4÷4=1, 4÷4=1, 4÷4=1 in 3rd `buffer`.