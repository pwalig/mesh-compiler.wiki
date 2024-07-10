# Mesh Reader Library

A single header file located in src/ folder, that makes it easier to read data form files made by mesh compiler.

Find file [here](https://github.com/pwalig/mesh-compiler/blob/main/src/meshReader.h) `mesh-compiler/src/meshReader.h`

## Usage

To use just copy the file to your project.

Library allows to define allocation_limit for single `mesh_reader::readBuffer()` call.  
Change definition in line 4 (is set to 10 MB by default), (definition is in bytes): 
``` C++
#pragma once
#include <fstream>
#include <vector>
#define allocation_limit 10485760 // 10 MB

//...
```
Delete or comment this line to get rid of the limit entirely.