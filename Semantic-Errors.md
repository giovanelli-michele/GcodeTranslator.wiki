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

### M-Instructions
The instructions recognized by the translator are the following
+ `M00` (or `m00`, `M0`, `m0`) that is the "Pause Program" instruction
+ `M03` (or `m03`, `M3`, `m3`) that is the "Tool clockwise rotation" instruction
+ `M04` (or `m04`, `M4`, `m4`) that is the "Tool counterclockwise rotation" instruction
+ `M05` (or `m05`, `M5`, `m5`) that is the "Stop tool" instruction
+ `M06` (or `m06`, `M6`, `m6`) that is used only with a T-instruction and it represents the change tool request
  + Note that a `M06` instruction is not valid without a `T` instruction immediately after.
  + See also [T-Instruction](https://github.com/giovanelli-michele/GcodeTranslator/wiki/Semantic-Errors#t-instruction)
+ `M08` (or `m08`, `M8`, `m8`) that is the "Activation of cooling lubrificant" instruction
+ `M09` (or `m09`, `M9`, `m9`) that is the "Deactivate cooling lubrificant" instruction
+ `M10` (or `m10`) that is the "Block workpiece" instruction
+ `M11` (or `m11`) that is the "Unblock workpiece" instruction
+ `M30` (or `m30`) that is the "End of Program" instruction
  + When a `M30` is found, it's also reported the final position of the tool

#### Example
`M0` will be translated to `Pause Program`

`m04` will be translated to `Tool counterclockwise rotation`

`M06 T0203` will be translated to `Change tool with the one at position 02 with configuration 03`

### T-Instruction
This instruction sets the new tool to be used. It is formed by two couples of numbers, the first related to the tool number and the second (optional) related to the tool configuration.

![tInstr](https://user-images.githubusercontent.com/43409154/78898377-fa74ae80-7a73-11ea-99d6-33f680015ed4.png)

Note that a `T` instruction is not valid without a `M06` instruction immediately before. See also See also [M-Instructions](https://github.com/giovanelli-michele/GcodeTranslator/wiki/Semantic-Errors#m-instructions)

#### Example
`M06 T05` will be translated to `Change tool with the one at position 05 with default configuration`
`M06 T0199` will be translated to `Change tool with the one at position 01 with configuration 99`