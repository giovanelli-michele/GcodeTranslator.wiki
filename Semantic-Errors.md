This section describes the semantic errors that the translator is able to recognize and report.

Once the input file has been completely parsed, all the semantic and syntactic errors that may be found are stored in a variable called `errorList`. Then, if this variable is not empty, its content is written in the error file. See also [Error file](https://github.com/giovanelli-michele/GcodeTranslator/wiki/Translator-Input-and-Output#error-file).

### `ERR_UNAUTHORIZED_TOOL_CHANGE_OP`
This error is detected when the translator detects a `M06` instruction without a `T` instruction immediately after.

If this type of error is recognized, in the `errorList` will be added the following message
```
Change tool requested but no tool specified
```

See also [T-Instruction](https://github.com/giovanelli-michele/GcodeTranslator/wiki/Project-prerequisits-and-constrains#t-instruction)

### `ERR_UNAUTHORIZED_TOOL_OP`
This error is detected when the translator detects a `T` instruction without a `M06` instruction immediately before.

If this type of error is recognized, in the `errorList` will be added the following message
```
Tool [T] specified without change request
```

See also [T-Instruction](https://github.com/giovanelli-michele/GcodeTranslator/wiki/Project-prerequisits-and-constrains#t-instruction)

### `ERR_UNKNOWN_G_INSTRUCTION`
This error is detected when the translator detects a `G` instruction with an unknown number.

If this type of error is recognized, in the `errorList` will be added the following message
```
G Instruction [gInstructionDetected] hasn't been identified and won't be handled
```

### `ERR_UNKNOWN_M_INSTRUCTION`
This error is detected when the translator detects a `M` instruction with an unknown number.

If this type of error is recognized, in the `errorList` will be added the following message
```
M Instruction [mInstructionDetected] hasn't been identified and won't be handled
```
