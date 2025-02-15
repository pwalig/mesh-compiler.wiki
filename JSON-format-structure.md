apart from .format files you can specify output file format with JSON files

# Structure

``` JSON
{
    "units": [
        {
            "name": "mesh",
            "preamble":[
                {
                    "type": "int4",
                    "value": -50
                },
            ]
        },
        {
            "output_file": "tests/acceptance/res/{mesh}_json_u.txt",
            "print_mode": "plainText",
            "preamble":[
                {
                    "value": "mesh"
                }
            ]
        }
    ]
}
```

Whole file must be an object with only one array member named `"units"`.

`"units"` must be an array of JSON objects of two allowed types:
* `file units`
* `helper units`

Each of them must have a `"preamble"` and `"buffers"` members, which must be arrays.
