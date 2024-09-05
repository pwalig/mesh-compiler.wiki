# `buffc`, `buffc2`, `buffc4`, `buffc8`

`preamble` `key-word` since `v1.0.0`

Can only be defined in `main preamble`.

## Behaviour

Outputs how many buffers are defined in `.format` file.

### Example

```.format
buffc
;
;
;
```
Above will produce binary file with only number 3 written as an integer on 4 bytes.