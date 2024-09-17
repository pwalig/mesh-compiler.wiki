# Usage

### Run program with arguments:  
`mesh-compiler.exe [file to compile] <path to .format file>`  
`[file to compile]` is mandatory, `<path to .format file>` is optional.

Program can be run with flags:  
* `-f <path to .format file>` - define path to .format file
* `-d` - show debug messages

to pass arguments out of order or skip them entirely.

default `<path to .format file>` is `.format`  

### If program was run with no arguments:  
`mesh-compiler.exe`  

then `> ` symbol will appear at which point you can enter commands in a same manner as passing arguments when running the program:

for example:  
`> <file to compile> <path to .format file>`  

or with flags:  
`> <file to compile> -d -f <output file name>`  

`> q` - closes application


## Check version <sub><sup>since v1.1.1<sup/><sub/>

If you run the program with just `-v` or `--version` version of the mesh compiler will be printed to the console.  
Version can be also queried after `> ` symbol
```
> --version
v1.1.1
```

## .format file
`.format` files determine the structure of the output file. Meaning what data to extract from input file and in what order / configuration to write that data to output file. See [[format file syntax]] for more information about `.format` files.