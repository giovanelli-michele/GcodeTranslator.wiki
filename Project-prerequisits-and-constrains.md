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

You can write one of the following code:
* `G0`
* `G00`
* `g0`
* `g00`

but if you write `G000` or `G00...0` it's considered a semantic error.

#### Example
`G0 Z10` will be translate in `Rapid positioning to [z=10]`

`G00 X30 Y50 Z1` will be translate in `Rapid positioning to [x=30, y=50, z=10]`

### G1
This istruction is the "Linear Move". 
It needs at least one coordinate `X`, `Y` or `Z`. 
If you specify more then one coordinate you can write them in the order that you like.

For more details of the linearCoordine see [Linear Coordinate](https://github.com/giovanelli-michele/GcodeTranslator/wiki/Project-prerequisits-and-constrains#linear-coordinate)

You can write one of the following code:
* `G1`
* `G01`
* `g1`
* `g01`

but if you write `G001` or `G00...1` it's considered a semantic error.

#### Example
`G1 Z10` will be translate in `Linear interpolation positioning to [z=10]`

`G01 X30 Y50 Z1` will be translate in `Linear interpolation positioning to [x=30, y=50, z=10]`

### G2
This istruction is the "Clockwise Arc". 
It needs at least one coordinate `X`, `Y` or `Z` for specifying the arrival coordinate. 
If you specify more then one coordinate you can write them in the order that you like.

For more details of the linearCoordine see [Linear Coordinate](https://github.com/giovanelli-michele/GcodeTranslator/wiki/Project-prerequisits-and-constrains#linear-coordinate)

It needs at least two coordinate `I`, `J` or `K`, for specifying the coordinate of the center of the circonference. 
If you specify more then two coordinate you can write them in the order that you like.

For more details of the Linear Coordinate see [Circular Coordinate](https://github.com/giovanelli-michele/GcodeTranslator/wiki/Project-prerequisits-and-constrains#circular-coordinate)

You can also write:
* `G1`
* `G01`
* `g1`
* `g01`

but if you write `G001` or `G00...1` it's considered a semantic error.

#### Example
`G1 Z10` will be translate in `Linear interpolation positioning to [z=10]`

`G01 X30 Y50 Z1` will be translate in `Linear interpolation positioning to [z=10]`

## Linear Coordinate
metti immagine

scrivi che possono essere scritte in maiuscolo e minuscolo


## Circular Coordinate

