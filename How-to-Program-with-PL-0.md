# 1.0: How to Program with PL/0

Programming in PL/0 consists of three main sections in a basic program. They are constant declarations, variable declarations, procedure declarations, and statements.

    const x = 5;
    var y;
    begin
      y := x;
    end.
_A Simple PL/0 Program_

Here we can see these things in action. The first line, const x = 5; is the constant declaration. The second line, var y;, is the variable declaration. The begin and end. designate the main program, and y := x; is a statement contained within this main program. 

Here is the same code with labels:

    Type                        Code	        Line
    Constant declaration        const x = 5;	0
    Variable declaration        var y;	        1
    Beginning of main program	begin	        2
    Statement	                y := x;	        3
    End of main program	        end             4
_A Simple PL/0 Program_

It is important to notice a few things about this code:

1. Constants and variables are declared once only. You will see in section 1.5, however, that they can be used more than once inside procedures.

2. Every line ends with a semicolon, except begin and end. These are statements, and every statement must be terminated with a semicolon, as seen in section 3. 

3. The final end has a period after it. Periods are used after the final end to designate the end of the program only.

## 1.1	Data Types

Though many of these words have not been explained yet, they are built from the most core of PL/0: data types. These are numbers (integers), variables, and constants. Procedures are also included in this, but they are explained in their own section, 1.5.

### 1.1.1	Integer

The most basic of all data types, they are used for everything. PL/0 supports only integers as numbers, and does not support complex numbers or real numbers. This means all numbers used within PL/0 are within the range of {..., -3, -2, -1, 0, 1, 2, 3, ...}, with no fractions or decimal points.

For mathematical operations, integers react differently than real numbers. In a normal division between real numbers, say ¾, the resulting number is 0.75. However, since only integers are allowed, the value becomes 0. In integer operations, the result truncates all numbers after the decimal place. It is important to remember this for all mathematical operations in PL/0.

###1.1.2	Variable (local and global)

A variable is a position on the stack (see section 5.1.1) with a designated name. In more simple terms, it is a space in the program which can hold an integer, whose location is found by calling its name.

We declare a variable by using the syntax var name; where var designates variable and name; designates the name of your variable. These names cannot be duplicated, must consist of only lowercase letters and numbers, and must begin with a letter. A variable name cannot begin with a number. It is also important to remember your semicolon after this declaration.

You may declare variables only once. You cannot write var x; var y;. To facilitate this, you may use an unlimited number of commas between names, in the format of var x,y,…;.

    const z = 2;
    var w,x,y;
    begin
      read w; 
      x := 3;
      y := 9;
    end.
_Correct Use of Data Types_

Here we can see the correct implementation of variables. Ignore all lines except var w,x,y; for now.

###1.1.3	Constant
A constant is similar to a variable, except that the value it holds cannot be changed, also known as a static variable. It uses the same name and usage conventions as variables, but the declaration is different.

Since a constant needs a value, we can declare a constant using the syntax const z = 2;. You can once again use commas between the declarations, in the format const z = 2, a = 6,…;. If you look at the sample of code given in the previous section, you can see a correct implementation of a constant. 

##1.2	Operators

Operators are important for any variables in PL/0. They are how you compare, perform mathematical operations on, or assign values to variables. Expressions will be explained in the following section, so for now, simply become familiar with the concepts introduced in this section.

###1.2.1	Assignment

Assignment, or giving a value to a variable, is very easy in PL/0. All you have to do is type the name of the variable you wish to assign a value to, followed by “:=”, then by whatever you want to put into this variable. You can have any number of mathematical operations after the “:=”, as long as your line ends with a semicolon and you close all parenthesis.

###1.2.2	Relational Operators

Relational operators are comparisons between two numbers. This is important for some code you’ll see later.

They consist of the following symbols:

    Symbol	What it does
    Odd 	tests if an expression is odd
    =	constant definition or check is two expressions are equal
    <>	test that two expressions do not equal eachother
    <	tests that left expression is less than right expression
    <=	tests that left expression is less than or equal to right expression
    >	tests that left expression is greater than right expression
    >=	 tests that left expression is greater than or equal to right expression

_Relational Operators_

###1.2.3	Mathematical Operators

These are what you should already know and love: math. All basic operations are supported (adding, subtracting, multiplying, and dividing).

To use use them, you simply enter a number or expression, then the operator (for example, “+”), followed by the number or expression you wish to use for the operation. 

The basic order of operations is followed, and parenthesis are included.

##1.3	Expressions

Expressions are defined as a series of numbers, variables, and mathematical operators, in appropriate order. Put more simply, they are mathematical expressions.

For example, “3+(4-2)” is an expression.

An example using variables: “a+b-c*(60-5+d)”

It is important to note that PL/0 does not understand the convention that “5(6+1)” is equivalent to “5*(6+1)”, and will error if it sees this used. You must include an operator between every variable and number. 
For a more exact definition of an expression, see section 3. 

##1.4	Statements

A statement is what PL/0 mainly deals with. It is the bulk of the code, and encompasses a large majority of all possible practices. 

###1.4.1	Assignments

Assignment, though previously explained, is a statement. Here we can see an example with the variable w being assigned the value of 0. 

    var w;
    begin
      w := 0;
    end.

_Assignment in PL/0_

###1.4.2	Read and Write

Reading and writing is important if you want the user’s input for the program. If you want the user to enter a value, you can use “read”, and if you want the user to see the value of a variable or constant, you can use “write”. 

    var x,w;
    begin
      x := 99;
      w := 32;
      read x;
      read w;
      write x;
      write w;
    end.

_Read and Write in PL/0_

Read and write support only one variable or constant name before the semicolon.

###1.4.3	While Do

While do statements are loops with a condition attached. They are declared using the conventions shown below.
For while do, you must present a condition using conditional operators. If this is evaluated as false, the program will end the loop.

    var w;
    begin
      w := 0;
      while w < 5 w := w + 1;
    end.

_While,Do  in PL/0_

Anything contained after the do will repeat until the condition is proven false. As with all loops, there is a danger of looping forever if implemented poorly. 

    var x,w;
    begin
      w := 0;
      while w < 5 do
      begin
        w := w * 2;
        x := x + 1;
      end;
    end.

_While,Do with Begin,End in PL/0_

If you wish to execute more than one statement after the do, you must encompass them in a begin end statement. 

###1.4.4	If, Then, Else

These operate similarly to while do, except that they do not loop, and only run once. 

    var w;
    begin
      if w > 5 then w := w * 2;
    end.

_If,Then in PL/0_

There must be a condition after “if”, followed by “then”. The statement after the then is executed if the condition if true, and skipped if not true. 

    var x,w;
    begin
      if w > 5 then
      begin
        w := w * 2;
        x := 1;
      end;
    end.

_If,Then with Begin,End in PL/0_

If you wish to execute more than one statement after the then, you must encompass them in a begin end statement.

If you wish to do some statement if the condition is evaluated as false, you can enter the line “else” followed by the statement you wish to execute. This follows the same conventions as before, where a single line is fine, but multiple lines need a begin end. 

##1.5	Procedures

These are useful for sectioning off parts of your code. They become separate programs which you can "call" to use.

###1.5.1	Declaration

To declare procedures, you must first designate the name. This is done using procedure name; followed by the code that you want your procedure to contain. 

This code is encompassed by a begin and end. Notice that the end is followed by a semicolon instead of a period, as seen previously. This is because whatever is contained within a procedure is a series of statements, and not the entire program, like you would expect with main. 

It is important to note that procedures can contain local variables and constants. These are declared in the same way that they were in main, except that they must come after you declare the procedure’s name.  These variables and constants cannot be used in main, and exist only within the procedure. Main cannot see that these variables and constants exist. 

    procedure mult;
    const j = 1;
    var i;
    begin
      read i;
      w := w * i * j;
    end;

_Procedure Declaration in PL/0_

###1.5.2	Calling

To call a procedure, simply use the statement call procedurename; . This can be used anywhere in the code, except for nested procedures, which you will see in section 1.5.4.
 
Procedures can call themselves (see the next section), and main can call any procedure at the lowest level. “Lowest level” designates that any procedures of, for example, level 2, cannot be called by main.

###1.5.3	Recursion

When a procedure calls itself, it practices what is called recursion. 

In recursion, you need two main things: a procedure to call and a return condition. This means that a procedure calls itself a limited number of times, and returns each time after a condition is met. If there is no condition to be met, it is likely that the code would run infinitely or run out of memory. 

It can be described as setting building blocks upon one another. The bottom block is main, and each new block is a procedure call. You call the procedure once, and a new block is added. The procedure does something, then calls itself again. A new block is added, it does its code, and a new block is added. This continues until the condition to return is met- which is when you start removing blocks. You then keep removing blocks until you’re back to main. 

    procedure add;
    begin
      w := w + 1;
      if w < 15 then call add;
    end;

_Recursive Procedure in PL/0_

We can see that this procedure calls itself if w, a variable from main, is less than 15. In this instance, the procedure adds one to w until it becomes larger than 14. The procedure to run is add, and the return condition is the testing of the variable w, so it is an adequate recursive procedure. 

It is also worthy to note that you should do something within the recursive procedure to change something. If you do not change anything, then your procedure will never return, and keep calling itself until it runs out of memory. 

###1.5.4	Nested Procedures

Nested procedures are extremely similar to normal procedures, except that they operate differently when being called. Here you can see the proper declaration of three nested procedures:

    procedure highest;
      procedure middle;
      var a;
        procedure lowest;
        const c = 9;
          begin
	      w := c;
	    end;
      begin
        read a;
        w := 9;
        call lowest;
      end;
    begin
      w := 7;
      call middle;
    end;

_Nested Procedure Declaration in PL/0_

They work just as normal procedures do, where you declare the name, then the variables or constants you wish to use. However, the difference is that the procedure declaration isn’t done when a new procedure is declared, therefore “nesting” it. 

This is used in many ways, and its most important property is that the only procedure that can be called by any other part of the program is the one of the lowest level; “highest” in this case. All other procedures, since they are nested into “highest”, can be called by highest only. 
