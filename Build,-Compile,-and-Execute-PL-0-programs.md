# 2.0: Build, Compile, and Execute PL/0 programs

The Compiler is composed of the following files:

1. **compiler.c**: The main driver of the program, this handles all the other files and executes them as needed.

2. **header.h**: This holds all the declarations used often throughout all files. It also includes a section for redefining filenames. If you don’t know how to use #define in C programming, please don’t change these names.

3. **scanner.h**: This scans your input file and generates a list of lexemes (kinds of symbols).

4. **parser.h**: This takes the result from scanner.h and analyzes it for errors. It then generates machine code for the given input file. If it is found to be correct, it sends the generated machine code to vm.h

5. **vm.h**: This takes the machine code from parser.h and executes it.

6. **input.txt**: This is your PL/0 code. It must be named this exactly, including the file extension .pl0. If you would like to change the input filename, edit nameCode in header.h, making sure to include the file’s extension. Complex file extensions are not supported, and it is strongly suggested to use either a plaintext or simple code editor to write your PL/0 code. 

With the following output files, which are all used/generated internally:

1. **cleaninput.txt**: This is your PL/0 cleaned of all comments.  

2. **lexemetable.txt**: This is a user friendly version of the lexeme list. See section 4 for a list all possible tokens and their meanings.

3. **lexemelist.txt**: The not so user friendly version of the lexeme table. This is used internally for analysis and machine code generation. 

4. **mcode.txt**: The machine code that was generated. See section 5.1.2 for more information on machine codes. 

5. **stacktrace.txt**: Includes the interpreted machine code, which is used internally, and a stack trace of when the code was executed. See section 5 for an explanation of the stack.

##2.1	Building the Compiler

It is assumed you are using a linuix-based terminal for all following instructions.
To build this compiler:

1. Make sure all files listed above are in the same directory, and named exactly as shown.

2. Open your terminal.

3. Run the command “gcc compiler.c –o compile”

You should now have a file called “compiler.o” in your directory, and are ready to execute.

##2.2	Executing the Compiler

If you have closed your terminal, please re-open it in order to execute the compiler.

In order to execute the compiler, run the command “./compile”

Alternatively, the following flags are available for your use:

* –l which instructs the compiler to display the lexeme list to the screen. This is the internal interpretation of the input file.

* –a which instructs the compiler to display the generated machine code to the screen. The meaning of these codes and their properties are listed in section five. 

* –v which instructs the compiler to display a stack trace for the execution of the input file. The stack is also explained in section five.

To use them, simply enter the flag after the execute command, making sure to put space between all flags. For example, in order to see the lexeme list, enter “./compile -l”. To see both the lexeme list and the stack trace, enter “./compile –l -v”, and in order to see all of them, enter “./compile –l –a -v”. They can be entered in any order.

Provided your PL/0 program is syntactically correct and can execute properly, the compiler will generate the output files described in the previous subsection. 

And, if there are any read or write statements in your code, the console will either prompt you or print a value, respectively. Please enter a reasonable number and then press enter for read statements.  
