This section describes the prerequisits and the costrains of the translator. 
This is an university project and it doesn't cover all the possibility and structure of the G-code language. 
The managed istructions, the sintax required and structures of the simplified G-code are listed below.

## G-Instructions
This is the structure use in ANTLRWorks to manage the G instructions.
![geometricInstruction](https://user-images.githubusercontent.com/43436702/78883215-7ad9e600-7a59-11ea-833b-1d4e6c7f9d23.png)

### G0
This istruction is the "Rapid Move". 
It needs at least one coordinate x, y or z. 
If you specify more then one coordinate you can write them in the order that you like.

You can also write `G0` or `G00`, but if you write `G000` or `G00...0`it's consider a semantic error.

For more details of the linearCoordine see [Linear Coordinate](https://github.com/giovanelli-michele/GcodeTranslator/wiki/Project-prerequisits-and-constrains#linear-coordinate)

#### Example
`G0 Z10`

`G00 X30 Y50 Z1`

### G1
This istruction is the "Linear Move". 
It needs at least one coordinate x, y or z. 
If you specify more then one coordinate you can write them in the order that you like.

You can also write `G0` or `G00`, but if you write `G000` or `G00...0`it's consider a semantic error.

For more details of the linearCoordine see [Linear Coordinate](https://github.com/giovanelli-michele/GcodeTranslator/wiki/Project-prerequisits-and-constrains#linear-coordinate)

#### Example
`G1 Z10`

`G01 X30 Y50 Z1`

## Linear Coordinate

## Circular Coordinate

