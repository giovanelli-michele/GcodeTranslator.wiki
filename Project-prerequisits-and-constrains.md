This section describes the prerequisits and the costrains of the translator. 
This is an university project and it doesn't cover all the possibility and structure of the G-code language. 
The managed istructions, the sintax required and structures of the simplified G-code are listed below.

## G-Instructions
This is the structure use in ANTLRWorks to manage the G instructions.
![geometricInstruction](https://user-images.githubusercontent.com/43436702/78880604-ef128a80-7a55-11ea-89f3-d860b49ab024.png)

### G0
This istruction is the "Rapid Move". 
It needs at least one coordinate x, y or z. 
If you specify more then one coordinate you can write them in the order that you like.

#### Example


