This section describes the prerequisits and the costrains of the translator. 
This is an university project and it doesn't cover all the possibility and structure of the G-code language. 
The managed istructions, the sintax required and structures of the simplified G-code are listed below.

## G-Instructions
This is the structure use in ANTLRWorks to manage the G instructions.
![geometricInstruction](https://user-images.githubusercontent.com/43436702/78883215-7ad9e600-7a59-11ea-833b-1d4e6c7f9d23.png)

### G0
This istruction is the "Rapid Move". 
It needs at least one coordinate `X`, `Y` or `Z`. 
If you specify more then one coordinate you can write them in the order that you like.

For more details of the linearCoordine see [Linear Coordinate](https://github.com/giovanelli-michele/GcodeTranslator/wiki/Project-prerequisits-and-constrains#linear-coordinate)

You can also write:
* `G0`
* `G00`
* `g0`
* `g00`

but if you write `G000` or `G00...0`it's consider a semantic error.

#### Example
`G0 Z10` will be translate in 

`G00 X30 Y50 Z1` will be translate in 

### G1
This istruction is the "Linear Move". 
It needs at least one coordinate `X`, `Y` or `Z`. 
If you specify more then one coordinate you can write them in the order that you like.

For more details of the linearCoordine see [Linear Coordinate](https://github.com/giovanelli-michele/GcodeTranslator/wiki/Project-prerequisits-and-constrains#linear-coordinate)

You can also write:
* `G1`
* `G01`
* `g1`
* `g01`

but if you write `G001` or `G00...1`it's consider a semantic error.

#### Example
`G1 Z10`

`G01 X30 Y50 Z1`

### G2
This istruction is the "Clockwise Arc". 
It needs at least one coordinate `X`, `Y` or `Z`. 
If you specify more then one coordinate you can write them in the order that you like.

For more details of the linearCoordine see [Linear Coordinate](https://github.com/giovanelli-michele/GcodeTranslator/wiki/Project-prerequisits-and-constrains#linear-coordinate)

You can also write:
* `G1`
* `G01`
* `g1`
* `g01`

but if you write `G001` or `G00...1`it's consider a semantic error.

#### Example
`G1 Z10`

`G01 X30 Y50 Z1`

## Linear Coordinate
metti immagine

scrivi che possono essere scritte in maiuscolo e minuscolo


## Circular Coordinate

