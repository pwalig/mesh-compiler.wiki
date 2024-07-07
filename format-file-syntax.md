# Format file syntax

## File structure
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

# Fields
Field definition consist of a `type` indicator and `value` or `suffix`