# 6.0: Error Codes

Error Number	Error Message	Explanation
0	Program is syntactically correct.	n/a
1	Invalid file input	Make sure the input file is named correctly or edit header.h's filename definitions
2	Use “=” not “:=”	Don’t use := when you’re not assigning a value to a variable.
3	Use “:=” not “=”	Always use := when assigning a value to a variable.
4	“=” expected after const declaration	When declaring a constant, it must be given a value.
5	Number expected after “=” with const	Constant declarations must be followed by =.
6	"then" expected after "if"	“then” must follow after an “if” statement.
7	"do" expected after "while"	“do” must follow after a “while” statement.
8	const, var, and procedure must be followed by an identifier	You must give a name to every constant, varable, and procedure when declaring it.
9	“:=” expected after identifier	Missing “:=” after a variable name.
10	Ident expected after “call”	The proper syntax is “call name;”
11	Relational operator expected	Missing a relational test.
12	Assignment to constants and procedures not allowed	You cannot assign a value to procedure names or constants. They are static.
13	Semicolon needed between statements	Missing a semicolon after a statement.
14	Cannot begin statement with this symbol	Check your program’s syntax.
15	Undeclared variable detected	Declare the variable before using it.
16	Unclosed parenthesis detected	All parenthesis must be closed.
17	Invalid operator	See operators section for correct implementation.
18	Invalid symbol	The symbol is not supported by PL/0.
19	";" expected	Missed a “;” in code
20	Number too long	A number is too long. Make it shorter.
21	Identifier too long	The name of a variable is too long. Make it shorter.
22	Generated code too long	Your program is too complicated for the compiler. Shorten or simplify your code.
23	Compiler has run out of memory	n/a
24	Period expected.	A period must be at the end of the program.
25	Var or const detected more than once	You can only declare variables and constants once per level. Merge the declarations into one.
26	Ident name declared twice	You can only declare variables or constants of the same name more than once if you are within a procedure. Rename the variable or constant.

_Error Codes_
