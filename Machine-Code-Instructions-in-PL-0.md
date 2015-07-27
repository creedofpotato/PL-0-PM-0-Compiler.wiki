# 5.0: Machine Code Instructions in PL/0

##5.1.1	The Stack

This will be a basic explanation of the stack, which appears both in the output file stacktrace.txt and if you enter the flag “-v” when executing the compiler. A stack is utilized internally in order to properly execute the input code.

A stack is defined as a set of data sections in which data can be stored during execution. Everything is stored in it, including variable values and various results of mathematical operations.

The lexical level (referred to as “level”) is the number of activation records minus 1, since it starts at zero. The first is level 0, the second is level 1, and so on.

An activation record, or AR, is defined as a section of the stack used for the main code of a block. Each procedure gains its own activation record when called, and though they cannot be shared, they can be accessed by any level, at any level.

                     pc  bp  sp  stack
    10  SIO  0   1   11   1   7  0 0 0 0 0 4 2 
    11  STO  0   4   12   1   6  0 0 0 0 2 4

_Figure 11: An Example of a Stack_

We are going to focus on the section of numbers at the end, the representation of the stack, after the 7 and 6 for both lines respectively. However, here are some quick definitions for the other numbers, by position:

1.	Line of code being executed

2.	The operation being executed, see section 5.1.2 for meanings

3.	The level for the operation being executed

4.	The value or line for the operation being executed

5.	The line number of the next line to be executed, or program counter (pc)

6.	The position of the bottom of the topmost activation record, or base pointer (bp)

7.	The number of elements in all activation records, or stack pointer (sp)

The first four spaces (shown above as three zeros) are reserved, and their meanings are:

1.	Reserved.

2.	The static link, or the positon of the activation record that is its most senior parent. Unless a special 
case, this will most likely have a value of one in any record after the first.

3.	The dynamic link, or the position of the previous activation record.

4.	The return address. This is the line number of the code to execute after a procedure is returned. 

Every position after these zeroes are used for variables, and since constants cannot be changed and procedure names do not hold values, they do not get a position (though they are acknowledged during execution). Variables are stored in the activation record where they were declared. We see that there are two positions after the zeros in the figure, and also a mysterious 2.

In the first line we see the result of a read, the 2, and in the second line we see the read’s value being stored into whatever variable was asked to be read, position 1. The 4 is already stored in another variable’s value, in position 2.

                     pc  bp  sp  stack
    21  INC  0   5   22  13  17  0 0 0 0 6 9 | 0 1 1 191 2 1 | 0 1 7 111 0 
    22  SIO  0   1   23  13  18  0 0 0 0 6 9 | 0 1 1 191 2 1 | 0 1 7 111 0 2

_A Stack with Three Activation Records_

Here we can see these things in action. Each “|” denotes a separation between activation records. This is not used internally, and is only displayed in order to make stacks easier to read.

We can see that the second record is pointing to the first with its values of “1 1 191” and has two new variables, “2 1”.  It will execute line number 191 when returned. The third record is pointing to the second with its values of “1 7 111”, with one new variable, “0”. It will execute line number 111 when returned.

###5.1.2	Machine Code Meanings

The machine code instructions are in the form “operation L M,” where operation is the operation code (op code), L is the level, and M is the address, data value, or mathematical operation.

Here are two definitions to make the following table easier to read:

* To push means to put a number onto the top of the stack.

* To pop means to take the number on the top of the stack and remove it or use it for something.

Op Code	Value	Explanation
1	LIT 0 M	Push a number, M, onto the stack
2	 OPR 0 0	Return from a function
	OPR 0 1	Multiply the number on the top of the stack by -1
	OPR 0 2	Pop the top two numbers on the stack, add them, and push their result
	OPR 0 3	Pop the top two numbers on the stack, subtract them, and push their result
	OPR 0 4	Pop the top two numbers on the stack, multiply them, and push their result
	OPR 0 5	Pop the top two numbers on the stack, divide them, and push their result
	OPR 0 6	Test if the final number on the stack is odd. If true, it pushes 1. If false, it pushes 0
	OPR 0 7	Not implemented
	OPR 0 8	Pop the top two numbers on the stack, and test if they are equal. If true, it pushes 1. If false, it pushes 0.
	OPR 0 9	Pop the top two numbers on the stack, and test if they are not equal. If true, it pushes 1. If false, it pushes 0.
	OPR 0 10	Pop the top two numbers on the stack, and test if the first is less than the second. If true, it pushes 1. If false, it pushes 0.
	OPR 0 11	Pop the top two numbers on the stack, and test if the first is less than or equal to the second. If true, it pushes 1. If false, it pushes 0.
	OPR 0 12	Pop the top two numbers on the stack, and test if the first is greater than the second. If true, it pushes 1. If false, it pushes 0.
	OPR 0 13	Pop the top two numbers on the stack, and test if the first is greater than or equal to the second. If true, it pushes 1. If false, it pushes 0.
3	LOD L M	Push the value contained L levels down, at position M
4	STO L M	Store the value on the top of the stack L levels down, at position M
5	CAL L M	Call a procedure, and return to line M when it returns.
6	INC 0 M	Push the value M onto the top of the  stack
7	JMP 0 M	Jump to line M
8	JPC 0 M	If the top of the stack is equal to zero, jump to line M
9	SIO 0 0	Display the top of the stack to the screen
	SIO 0 1	Read a value from the screen
	SIO 0 2	Halt
Table 5: Machine Code Instructions for PL/0
