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

**NOTE**: if it has been specified `G90`, the omitted coordinates in the istruction `G0` will be completed with the coordinates used in the previous istructions. 

#### Example

* ```gcode
  G90
  G0 Z10
  ``` 
  will be translated to `Rapid positioning to [x=previous_x, y=previous_y, z=10]`

* ```gcode
  G90
  G00 X30 Y50 Z10
  ``` 
  will be translated to `Rapid positioning to [x=30, y=50, z=10]`

* ```gcode
  G91
  G0 Z10
  ``` 
  will be translated to `Rapid positioning to [z=10]`

* ```gcode
  G91
  G0 X30 Y50 Z10
  ``` 
  will be translated to `Rapid positioning to [x=30, y=50, z=10]`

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

**NOTE**: if it has been specified `G90`, the omitted coordinates in the istruction `G1` will be completed with the coordinates used in the previous istructions.

#### Example
* ```gcode
  G90
  G1 Z10.25
  ``` 
  will be translated to `Linear interpolation to [x=previous_x, y=previous_y, z=10.25]`

* ```gcode
  G90
  G01 X30.24 Y50.356 Z10
  ``` 
  will be translated to `Linear interpolation to [x=30.24, y=50.356, z=10]`

* ```gcode
  G91
  G1 Z10
  ``` 
  will be translated to `Linear interpolation to [z=10]`

* ```gcode
  G91
  G1 X30 Y50 Z10
  ``` 
  will be translated to `Linear interpolation to [x=30, y=50, z=10]`

### G2
This istruction is the "Clockwise Arc". 
It needs at least one coordinate `X`, `Y` or `Z` for specifying the arrival coordinate. 
If you specify more then one coordinate you can write them in the order that you like.

For more details of the linearCoordine see [Linear Coordinate](https://github.com/giovanelli-michele/GcodeTranslator/wiki/Project-prerequisits-and-constrains#linear-coordinate)

It needs at least two coordinate `I`, `J` or `K`, for specifying the coordinate of the center of the circonference. 
If you specify more then two coordinate you can write them in the order that you like.

For more details of the Linear Coordinate see [Circular Coordinate](https://github.com/giovanelli-michele/GcodeTranslator/wiki/Project-prerequisits-and-constrains#circular-coordinate)

You can write one of the following code:
* `G2`
* `G02`
* `g2`
* `g02`

but if you write `G002` or `G00...2` it's considered a semantic error.

**NOTE**: if it has been specified `G90`, the omitted coordinates in the istruction `G2` will be completed with the coordinates used in the previous istructions.

#### Example

* ```gcode
  G90
  G02 Z10 I40 J85
  ``` 
  will be translated to `Circular clockwise interpolation to [x=previous_x, y=previous_y, z=10] with center in [x=40, y=85]`

* ```gcode
  G90
  G02 X12.40 Y50 Z1 I40 K80
  ``` 
  will be translated to `Circular clockwise interpolation to [x=12.4, y=50, z=1] with center in [x=40, z=80]`

* ```gcode
  G91
  G02 Z10 I40 J85
  ``` 
  will be translated to `Circular clockwise interpolation to [z=10] with center in [x=40, y=85]`

* ```gcode
  G91
  G02 X12.40 Y50 Z1 I40 K80
  ``` 
  will be translated to `Circular clockwise interpolation to [x=12.40, y=10, z=1] with center in [x=40, z=80]`

### G3
This istruction is the "Counter-Clockwise Arc". 
It needs at least one coordinate `X`, `Y` or `Z` for specifying the arrival coordinate. 
If you specify more then one coordinate you can write them in the order that you like.

For more details of the linearCoordine see [Linear Coordinate](https://github.com/giovanelli-michele/GcodeTranslator/wiki/Project-prerequisits-and-constrains#linear-coordinate)

It needs at least two coordinate `I`, `J` or `K`, for specifying the coordinate of the center of the circonference. 
If you specify more then two coordinate you can write them in the order that you like.

For more details of the Linear Coordinate see [Circular Coordinate](https://github.com/giovanelli-michele/GcodeTranslator/wiki/Project-prerequisits-and-constrains#circular-coordinate)

You can write one of the following code:
* `G3`
* `G03`
* `g3`
* `g03`

but if you write `G003` or `G00...3` it's considered a semantic error.

#### Example
`G3 Z10 I40 J85` will be translated in `Circular counterclockwise interpolation to [z=10] with center in [x=40, y=85]`

`G03 X12.40 Y50 Z1 I40 K80` will be translated in `Circular counterclockwise interpolation to [x=12.40, y=10, z=1] with center in [x=40, z=80]`

### G40
This istruction is the "Compensation Tool Off". 
It doesn't need any other parameters. 

The tool recognizes both `G40` and `g40`.

#### Example
`G40` will be translated in `Tool radius compensation disabled`

### G41
This istruction is the "Compensation Tool Left". 
It doesn't need any other parameters. 

The tool recognizes both `G41` and `g41`.

#### Example
`G41` will be translated in `Tool radius compensation left`

### G42
This istruction is the "Compensation Tool Right". 
It doesn't need any other parameters. 

The tool recognizes both `G42` and `g42`.

#### Example
`G42` will be translated in `Tool radius compensation right`

### G90
This istruction is the "Set to Absolute Positioning". 
It doesn't need any other parameters. 

The tool recognizes both `G90` and `g90`.

#### Example
`G90` will be translated in `Absolute programming`

### G91
This istruction is the "Set to Relative Positioning". 
It doesn't need any other parameters. 

The tool recognizes both `G91` and `g91`.

#### Example
`G91` will be translated in `Incremental programming`

### G94
This istruction is the "Feed Rate Mode (Units per Minute)". 
It doesn't need any other parameters. 

The tool recognizes both `G94` and `g94`.

#### Example
`G94` will be translated in `Measure unit for feed rate instruction set to [mm/min]`

### G95
This istruction is the "Feed Rate Mode (Units per Revolution)". 
It doesn't need any other parameters. 

The tool recognizes both `G95` and `g95`.

#### Example
`G95` will be translated in `Measure unit for feed rate instruction set to [mm/rev]`

### G96
This istruction is the "Speed Rate Mode (Units per Minute)". 
It doesn't need any other parameters. 

The tool recognizes both `G96` and `g96`.

#### Example
`G96` will be translated in `Measure unit for speed rate instruction set to [m/min]`

### G97
This istruction is the "Speed Rate Mode (Units per Revolution)". 
It doesn't need any other parameters. 

The tool recognizes both `G97` and `g97`.

#### Example
`G97` will be translated in `Measure unit for speed rate instruction set to [rev/min]`

## Linear Coordinate
This is the ANTlr structure uses for dealing with linear coordinate. 
![linearCoordinate](https://user-images.githubusercontent.com/43436702/78892934-91d50400-7a6a-11ea-95ca-741353e8d6d9.png)

As you can see this grantes the use of all the possible write combinations of the coordinates, but requires at least one coordinate.
It's senseless to allow the optionality of all coordinates.

The tool recognizes both `X` and `x`, `Y` and `y` or `Z` and `z`.

## Circular Coordinate
This is the ANTlr structure uses for dealing with circular coordinate. 
![circularCoordinate](https://user-images.githubusercontent.com/43436702/78892920-88e43280-7a6a-11ea-95d4-8a781aed8485.png)

As you can see this grantes the use of all the possible write combinations of the coordinates, but requires at least two coordinate, indeed the circular coordinate can't be expressed in relative mode, so for identifying a point in the plan you have to use at least two value. The last one value is the  same plan.

## Technological instructions
These instructions are used in order to enable or disable a particular function for the Numeric Control Machine, or to set a particular working mode. `S`, `E`, `F`, `M` and `T`-Instructions are part of the technological instructions and are managed in this tool.

For sake of simplicity, an order has been imposed for which these instructions are present in each line of code. Accordingly, a recognized sequence of technological instructions must follow this automaton.

![technologialInstrction](https://user-images.githubusercontent.com/43409154/78884028-97c2e900-7a5a-11ea-93d1-27760609e76f.png)

### S-Instruction
This instruction sets the "Speed rate" value. It needs any integer or float number.

The tool recognizes both `S` and `s`.

#### Example
`S1200` will be translated to `Speed rate value = 1200`

`s4.01022`  will be translated to `Speed rate value = 4.01022`

### E-Instruction
This instruction sets the "Precision feed rate" value. It needs any integer or float number.

The tool recognizes both `E` and `e`.

#### Example
`E10` will be translated to `Precision feed rate value  = 10`

`e0.2` will be translated to `Precision feed rate value  = 0.2`

### F-Instruction
This instruction sets the "Feed rate" value. It needs any integer or float number.

The tool recognizes both `F` and `f`.

#### Example
`F15` will be translated to `Feed rate value  = 15`

`f0.04` will be translated to `Feed rate value  = 0.04`