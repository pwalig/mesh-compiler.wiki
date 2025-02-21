## `bone_child`

```.json
{
    "default type": "uint4",
    "suffixes amount": 0,
    "max suffix values": { },
    "counting group": "per bone child",
    "available since": "v2.3.0"
}
```

## note

I didn't bother to implement this one since you can retrieve bone hierarchy with `bone_parent`, apart from that: more often you will be using `m_bone_child` since in most files skeletons are associated with meshes.

trying to compile with this field in `.format` file will yield an error