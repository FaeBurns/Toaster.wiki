### Instruction Set

Notes:
Some registers are constant and present regardless of configuration.  
The $acc register stores the result of mathematical operations.  
The $t register stores the result of test operations.  
The $ra register holds the line that a jump return instruction will jump to  
The $rv register holds a value returned from a jump return instruction  
The $s registers ($s0, $s1, etc.) are stack registers and will vary in count depending on configuration.  
  
Any time a jump or branch instruction requires a label, a constant or register can be used instead  
This will jump to the first instruction on or after the line specified by index or label  

Arguments followed by a question mark are optional  


Argument Types  
Arguments with the same shorthand letter can be used interchangeably  


Name | Shorthand | Example| Description
:--- | :---: | :--- | ---:
Register | **R** | `$name` | Registers can hold a 16 bit value ranging from 0 to 65535
Pin | **P** | `.p0` | Pins can send and receive boolean values
Pin Range | **M** | `.p0..p19` | Pin Ranges define a range of pins via a start and end index
Pin Length | **M** | `.p0:20` | Pin Lengths define a range of pins via a start index and length
Label | **L** | `:name` | Labels define a named location for the program to jump to
Binary Constant | **C** | `0b10011001` | Binary constants are one way of expressing constant values
Hex Constant | **C** | `0xFF99` | Hexadecimal constants are one way of expressing constant values
Integer Constant | **C** | `155` | Integer constants are one way of expressing constant values


Name | Calling Code | Signature | Description | Category
:--- | :--- | :--- | ---: | :---
Move | `mov` | **R, R/C** | Copies a value from B to A | Move
Move shift right | `msr` | **R, R/C, R/C** | Copies a value from B to A while shifting it C bits to the right | Move
Move shift left | `msl` | **R, R/C, R/C** | Copies a value from B to A while shifting it C bits to the left | Move
OR | `ior` | **R, R/C** | Executes an OR operation on A and B then moves the result into A | Move
AND | `and` | **R, R/C** | Executes an AND operation on A and B then moves the result into A | Move
XOR | `xor` | **R, R/C** | Executes an XOR operation on A and B then moves the result into A | Move
NOT | `not` | **R** | Inverts the bits in the target register | Move
Add | `add` | **R/C, R/C?** | Adds two values together | Mathematical
Subtract | `sub` | **R/C, R/C?** | Subtracts B from A | Mathematical
Multiply | `mul` | **R/C, R/C?** | Multiplies A and B | Mathematical
Divide | `div` | **R/C, R/C?** | Divides A by B (Floor) | Mathematical
Test are equal | `teq` | **R/C, R/C** | Tests to see if two values are equal | Test
Test not equal | `tne` | **R/C, R/C** | Tests to see if two values are not equal | Test
Test greater than | `tgt` | **R/C, R/C** | Tests to see if A is greater than B | Test
Test less than | `tlt` | **R/C, R/C** | Tests to see if A is less than B | Test
Branch are equal | `beq` | **L/R/C, R/C, R/C** | Jumps to the label if A is equal to B | Branch
Branch not equal | `bne` | **L/R/C, R/C, R/C** | Jumps to the label if A is not equal to B | Branch
Branch greater than | `bgt` | **L/R/C, R/C, R/C** | Jumps to the label if A is greater than B | Branch
Branch less than | `blt` | **L/R/C, R/C, R/C** | Jumps to the label if B is greater than A | Branch
Jump | `jmp` | **L/R/C** | Jumps to the label | Jump
Jump set return | `jsr` | **L/R/C** | Jumps to the label and sets the $ra register to the next line <br> Adds a new frame to the stack | Jump
Return | `ret` | **R/C?** | Pops a frame off the stack and jumps to $ra <br> If an argument is supplied the value will be stored in $rv | Jump
Return if true | `rit` | **R/C?** | Pops a frame of the stack and jumps to $ra if $t is 1 <br> If an argument is supplied the value will be stored in $rv | Jump
Return if false | `rif` | **R/C?** | Pops a frame of the stack and jumps to $ra if $t is 0 <br> If an argument is supplied the value will be stored in $rv | Jump
Set Pin(s) | `stp` | **P/M, R/C** | Sets a pin or range of pins to the bits found in B | Pin
Set Pin(s) low | `stl` | **P/M** | Sets a pin or range of pins to false | Pin
Load Pin(s) | `ldp` | **R, P/M** | Without clearing A, sets the least significant bits to those found on the input pin(s) | Pin
Sleep | `slp` | **R/C** | Sleep for the n ticks | Flow