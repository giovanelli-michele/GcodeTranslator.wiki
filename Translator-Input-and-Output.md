## Input file
The translator accepts any G-code input file named `input.file` (extension must be `.file`). This input file has to be stored in the `resources` folder.

Note that it's necessary to add an empty line ad the end of the file, otherwise a Syntax Error will be reported.

Accepted code
```gcode
;Example
G90 M06 T02
G95
G97 S1200 E15 F0.2 M03 M08
G00 X30 Y50 Z1
G00 Z1
G00 Z100 M05 M09 M30


```

Syntax error detected
```gcode
;Example
G90 M06 T02
G95
G97 S1200 E15 F0.2 M03 M08
G00 X30 Y50 Z1
G00 Z1
G00 Z100 M05 M09 M30
```

## Running translation
Once a valid `input.file` is copied in the proper folder, execute the translation by running the [ParserTester main method](https://github.com/giovanelli-michele/GcodeTranslator/blob/master/src/testerPackage/ParserTester.java) in the `testerPackage` package.

## Output file
In the `resources` folder, after the translation of the `input.file`, if no error is detected the translation can be found in the `parser.ANTLR.out.txt` file.

## Error file
In the `resources` folder, after the translation of the `input.file`, the errors that may be found are written in the `parser.ANTLR.err.txt` file.