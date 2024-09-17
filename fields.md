# `fields`

`preamble` `key-word` since `v1.0.0`

size of single `field`

## Behaviour in `main preamble`.

Outputs sizes (in bytes) of a each of the `fields` of each of the `buffers`.

### Example

```.format
begin file a.out
fields
; vertex.x vertex.y vertex.z
; uv0.x uv0.y
; indice.0 indice.1 indices.2
end
```
In the above `fields` `key-word` will produce following values: 4, 4, 4, 4, 4, 4, 4, 4.

## Behaviour in `buffer preamble`.

Outputs size (in bytes) of each of the `fields` of the `buffer`. Size will be divided by 'counting base`.

### Example

```.format
begin file a.out

fields ; vertex.x vertex.y vertex.z
fields ; uv0.x uv0.y
fields ; indice.0 indice.1 indices.2
end
```
In the above `fields` `key-word` will produce following values: 4, 4, 4 in 1st `buffer`, 4, 4 in 2nd `buffer` and 4, 4, 4 in 3rd `buffer`.