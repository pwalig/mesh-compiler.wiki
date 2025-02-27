# Usage

### Run program with arguments:  
`mesh-compiler.exe [file to compile] <format file>`  
`[file to compile]` is mandatory, `<format file>` is optional.

Program can be run with flags:  
* `-f <format file>` - define path to .format file
* `-d` - show debug messages
* `--format`, `--debug` alternative spellings for the above <sub><sup>since v2.2.0<sup/><sub/>
* `-v`, `--version` - show version <sub><sup>since v1.1.1<sup/><sub/>
* `-h`, `--help` - print help message <sub><sup>since v2.2.0<sup/><sub/>
* `-t`, `--thread` - run program on multiple threads (one thread per output file) <sub><sup>since v2.4.0<sup/><sub/>

default `<format file>` is `.format`

### If program was run with no arguments:  
`mesh-compiler.exe`  

then `> ` symbol will appear at which point you can enter commands in a same manner as passing arguments when running the program:

for example:  
`> <file to compile> <path to .format file>`  

or with flags:  
`> <file to compile> -d -f <format file>`  

`> q` - closes application

## .format file
`.format` files determine the structure of the output file. Meaning what data to extract from input file and in what order / configuration to write that data to output file. See [[format file syntax]] for more information about `.format` files. See also [JSON alternative to `.format files`](https://github.com/pwalig/mesh-compiler/wiki/JSON-format-structure).