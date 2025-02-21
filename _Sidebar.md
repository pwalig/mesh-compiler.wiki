## [[Home]]

## [[running the program]]

## [[format file syntax]]

## [[JSON format structure]] <sub><sup>since v2.2.0<sup/><sub/>

### `preamble key-words`:
  * [`buffu`](https://github.com/pwalig/mesh-compiler/wiki/buffu)
  * [`buffs`](https://github.com/pwalig/mesh-compiler/wiki/buffs)
  * [`entryu`](https://github.com/pwalig/mesh-compiler/wiki/entryu)
  * [`entryb`](https://github.com/pwalig/mesh-compiler/wiki/entryb)
  * [`entrys`](https://github.com/pwalig/mesh-compiler/wiki/entrys)
  * [`fieldu`](https://github.com/pwalig/mesh-compiler/wiki/fieldu)
  * [`fieldb`](https://github.com/pwalig/mesh-compiler/wiki/fieldb)
  * [`fielde`](https://github.com/pwalig/mesh-compiler/wiki/fielde)
  * [`fields`](https://github.com/pwalig/mesh-compiler/wiki/fields)

### `output value key-words:`
  * [`i`](https://github.com/pwalig/mesh-compiler/wiki/indice), [`indice`](https://github.com/pwalig/mesh-compiler/wiki/indice)
  * [`v`](https://github.com/pwalig/mesh-compiler/wiki/vertex), [`vertex`](https://github.com/pwalig/mesh-compiler/wiki/vertex)
  * [`n`](https://github.com/pwalig/mesh-compiler/wiki/normal), [`normal`](https://github.com/pwalig/mesh-compiler/wiki/normal)
  * [`t`](https://github.com/pwalig/mesh-compiler/wiki/tangent), [`tangent`](https://github.com/pwalig/mesh-compiler/wiki/tangent)
  * [`b`](https://github.com/pwalig/mesh-compiler/wiki/bitangent), [`bitangent`](https://github.com/pwalig/mesh-compiler/wiki/bitangent)
  * [`uv`](https://github.com/pwalig/mesh-compiler/wiki/texture_coordinate), [`tc`](https://github.com/pwalig/mesh-compiler/wiki/texture_coordinate), [`tex_coord`](https://github.com/pwalig/mesh-compiler/wiki/texture_coordinate), [`texture_coordinate`](https://github.com/pwalig/mesh-compiler/wiki/texture_coordinate)
  * [`vertex_color`](https://github.com/pwalig/mesh-compiler/wiki/vertex_color)
  * [`bone_id`](https://github.com/pwalig/mesh-compiler/wiki/bone_id) <sub><sup>since v2.1.0<sup/><sub/>
  * [`bone_weight`](https://github.com/pwalig/mesh-compiler/wiki/bone_weight) <sub><sup>since v2.1.0<sup/><sub/>
  * [`off_matr`](https://github.com/pwalig/mesh-compiler/wiki/offset_matrix), [`off_matrix`](https://github.com/pwalig/mesh-compiler/wiki/offset_matrix), [`offset_matr`](https://github.com/pwalig/mesh-compiler/wiki/offset_matrix), [`offset_matrix`](https://github.com/pwalig/mesh-compiler/wiki/offset_matrix) <sub><sup>since v2.0.0<sup/><sub/>
  * [`bone_parent`](https://github.com/pwalig/mesh-compiler/wiki/bone_parent) - index of parent bone <sub><sup>since v2.3.0<sup/><sub/>
  * [`bone_child`](https://github.com/pwalig/mesh-compiler/wiki/bone_child) - index of child bone <sub><sup>since v2.3.0<sup/><sub/>
  * [`m_off_matr`](https://github.com/pwalig/mesh-compiler/wiki/m_offset_matrix), [`m_off_matrix`](https://github.com/pwalig/mesh-compiler/wiki/m_offset_matrix), [`m_offset_matr`](https://github.com/pwalig/mesh-compiler/wiki/m_offset_matrix), [`m_offset_matrix`](https://github.com/pwalig/mesh-compiler/wiki/m_offset_matrix) <sub><sup>since v2.2.0<sup/><sub/>
  * [`m_bone_parent`](https://github.com/pwalig/mesh-compiler/wiki/m_bone_parent) - index of parent bone <sub><sup>since v2.3.0<sup/><sub/>
  * [`m_bone_child`](https://github.com/pwalig/mesh-compiler/wiki/m_bone_child) - index of child bone <sub><sup>since v2.3.0<sup/><sub/>

  * [`position_key`](https://github.com/pwalig/mesh-compiler/wiki/position_key) <sub><sup>since v2.0.0<sup/><sub/>
  * [`rotation_key`](https://github.com/pwalig/mesh-compiler/wiki/rotation_key) <sub><sup>since v2.0.0<sup/><sub/>
  * [`scale_key`](https://github.com/pwalig/mesh-compiler/wiki/scale_key) <sub><sup>since v2.0.0<sup/><sub/>

  * [`position_time`](https://github.com/pwalig/mesh-compiler/wiki/position_timestamp), [`position_timestamp`](https://github.com/pwalig/mesh-compiler/wiki/position_timestamp), [`position_key_time`](https://github.com/pwalig/mesh-compiler/wiki/position_timestamp), [`position_key_timestamp`](https://github.com/pwalig/mesh-compiler/wiki/position_timestamp) <sub><sup>since v2.0.0<sup/><sub/>

  * [`rotation_time`](https://github.com/pwalig/mesh-compiler/wiki/rotation_timestamp), [`rotation_timestamp`](https://github.com/pwalig/mesh-compiler/wiki/rotation_timestamp), [`rotation_key_time`](https://github.com/pwalig/mesh-compiler/wiki/rotation_timestamp), [`rotation_key_timestamp`](https://github.com/pwalig/mesh-compiler/wiki/rotation_timestamp) <sub><sup>since v2.0.0<sup/><sub/>

  * [`scale_time`](https://github.com/pwalig/mesh-compiler/wiki/scale_timestamp), [`scale_timestamp`](https://github.com/pwalig/mesh-compiler/wiki/scale_timestamp), [`scale_key_time`](https://github.com/pwalig/mesh-compiler/wiki/scale_timestamp), [`scale_key_timestamp`](https://github.com/pwalig/mesh-compiler/wiki/scale_timestamp) <sub><sup>since v2.0.0<sup/><sub/>

  * [`duration`](https://github.com/pwalig/mesh-compiler/wiki/duration) <sub><sup>since v2.0.0<sup/><sub/>
  * [`ticks_per_second`](https://github.com/pwalig/mesh-compiler/wiki/ticks_per_second) <sub><sup>since v2.0.0<sup/><sub/>

[[field counting rules]]

## [[mesh reader library]]

## older wikis
### [[running the program v1]]
### format file syntax
*  [1.0.0](https://github.com/pwalig/mesh-compiler/wiki/format-file-syntax-v1.0.0)  
*  [1.1.0 - 1.1.1](https://github.com/pwalig/mesh-compiler/wiki/format-file-syntax-v1.1.x)  

`key-words`:
  * [`buffc`](https://github.com/pwalig/mesh-compiler/wiki/buffc)
  * [`buffs`](https://github.com/pwalig/mesh-compiler/wiki/buffs-v1)
  * [`entrya`](https://github.com/pwalig/mesh-compiler/wiki/entrya)
  * [`entryc`](https://github.com/pwalig/mesh-compiler/wiki/entryc)
  * [`entrys`](https://github.com/pwalig/mesh-compiler/wiki/entrys-v1)
  * [`fielda`](https://github.com/pwalig/mesh-compiler/wiki/fielda)
  * [`fielde`](https://github.com/pwalig/mesh-compiler/wiki/fielde-v1)
  * [`fieldc`](https://github.com/pwalig/mesh-compiler/wiki/fieldc)
  * [`fields`](https://github.com/pwalig/mesh-compiler/wiki/fields-v1)

[[field counting rules v1]]