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
+ `M00` (or `m00`, 'M0', 'm0')

### T-Instructions
