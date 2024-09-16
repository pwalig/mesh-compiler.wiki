# Field counting

## Introduction

Different `field values` exist in different amounts. For example mesh will usually have different amount of vertices and indices.

`field types` can be divided into `cointing groups` and `sub counting groups` based on amount of data they will output.

`Fields` from different `counting groups` cannot be present in the same `unit`.  
`Fields` from different `sub counting groups` cannot be present in the same `buffer` definition.

`Constants` do not collide with any `counting group` and can be added freely to any `buffer` definition. With only restriction that `buffer` must contain at least one `variable type` in order to determine how many times to repeat the `constant`.

## Counting groups:
* **per mesh:**
  * **per indice:**
    * `i`, `indice` - indice

  * **per vertex:**
    * `v`, `vertex` - vertex
    * `n`, `normal` - normal
    * `t`, `tangent` - tangent
    * `b`, `bitangent` - bitangent
    * `tex_coord` - texture coordinate / uv set 0
    * `uv0` - uv set 0
    * `vertex_color` - vertex color 0 <sub><sup>since v1.1.0<sup/><sub/>

* **per skeleton:**
  * **per bone:**
    * `offset_matrix`

* **per animation**
  * `duration`
  * `ticks per second`

  * **per animation channel**
    * `timestamp`
    * `key_position`


`Buffers` with `field` definitions from **per vertex** group will write to output file as many `entries` as there are vertices.

# Entries

An `entry` is one repetition of all `fields` specified in one `buffer` in `.format` file. In the followig:
```.format

; vertex.x vertex.y vertex.z
```
`vertex.x` `vertex.y` `vertex.z` make up one `entry`.

# Example
```.format

; vertex.x vertex.y vertex.z
```
Suppose mesh has 100 vertices. The above will output 100×3=300 floating point values (4 bytes each) to the output file. File will have total size of 300×4=1200 bytes.