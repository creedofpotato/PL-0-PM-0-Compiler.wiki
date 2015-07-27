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

###1.2.1	Assignment

###1.2.2	Relational Operators

###1.2.3	Mathematical Operators

##1.3	Expressions

##1.4	Statements

###1.4.1	Assignments

    var w;
    begin
      w := 0;
    end.

_Assignment in PL/0_

###1.4.2	Read and Write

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

###1.4.3	While Do

    var w;
    begin
      w := 0;
      while w < 5 w := w + 1;
    end.

_While,Do  in PL/0_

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

###1.4.4	If, Then, Else

    var w;
    begin
      if w > 5 then w := w * 2;
    end.

_If,Then in PL/0_

    var x,w;
    begin
      if w > 5 then
      begin
        w := w * 2;
        x := 1;
      end;
    end.

_If,Then with Begin,End in PL/0_
