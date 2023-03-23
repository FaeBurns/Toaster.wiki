### Instruction Set

Notes:
Some registers are constant and present regardless of configuration.  
The $acc register stores the result of mathematical operations.  
The $t register stores the result of test operations.  
The $s registers ($s0, $s1, etc.) are stack registers and will vary in count depending on configuration.  


Argument Types  
Arguments with the same shorthand letter can be used interchangeably  


Name | Shorthand | Signature | Description
:--- | :---: | :--- | ---:
Register | **R** | `$name` | Registers can hold a 16 bit value ranging from 0 to 65535
Pin | **P** | `.p0` | Pins can send and receive boolean values
Pin Range | **M** | `.p0..p19` | Pin Ranges define a range of pins via a start and end index
Pin Length | **M** | `.p0::20` | Pin Lengths define a range of pins via a start index and length
Label | **L** | `:name` | Labels define a named location for the program to jump to
Binary Constant | **C** | `0b10011001` | Binary constants are one way of expressing constant values
Hex Constant | **C** | `0xFF99` | Hexadecimal constants are one way of expressing constant values
Integer Constant | **C** | `155` | Integer constants are one way of expressing constant values


Name | Calling Code | Signature | Description
:--- | :--- | :--- | ---:
Move | `mov` | **R, R/C** | Copies a value from B to A
Add | `add` | **R/C, R/C** | Adds two values together and stores them in the accumulator
Subtract | `sub` | **R/C, R/C** | Subtracts B from A and stores the result in the accumulator
Multiply | `mul` | **R/C, R/C** | Multiplies A and B and stores the result in the accumulator
Divide | `div` | **R/C, R/C** | Divides A by B (Floor) and stores the result in the accumulator.
