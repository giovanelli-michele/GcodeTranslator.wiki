## Input file
The translator accepts any G-code input file named `input.file` (extension must be `.file`). This input file has to be stored in the `resources` folder.

## Running translation
Once a valid `input.file` is copied in the proper folder, execute the translation by running the [ParserTester main method](https://github.com/giovanelli-michele/GcodeTranslator/blob/master/src/testerPackage/ParserTester.java) in the `testerPackage` package.

## Output file
In the `resources` folder, after the translation of the `input.file`, if no error is detected the translation can be found in the `parser.ANTLR.out.txt` file.

## Error file
In the `resources` folder, after the translation of the `input.file`, the errors that may be found are written in the `parser.ANTLR.err.txt` file.