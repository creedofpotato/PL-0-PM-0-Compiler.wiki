# 3.0: EBNF Grammar of PL/0

    program = block "." .
    block = const-declaration  var-declaration  procedure-declaration  statement .
    const-declaration = [“const” ident “=” number {“,” ident “=” number} “;”] .
    var-declaration = [“var” ident {“,” ident} “;” ] .
    procedure-declaration = {“procedure” ident “;” block “;”} .
    statement = [ ident ":=" expression
                           | "call" ident 
                           | "begin" statement {";" statement } "end" 
                           | "if" condition "then" statement 
                           | "while" condition "do" statement
                           | "read" ident
                           | "write" ident] .
    condition = "odd" expression 
                           | expression rel-op expression .
    rel-op = "="|"<>"|"<"|"<="|">"|">=" .
    expression = [ "+"|"-"] term { ("+"|"-") term} .
    term = factor { ("*" | "/") factor} .
    factor = ident | number | "(" expression ")" .
    number = digit {digit} .
    ident = letter {letter | digit} .
    digit = "0"|"1"|"2"|"3"|"4"|"5"|"6"|"7"|"8"|"9" .
    letter = "a"|"b"|"c"|... |"x"|"y"|"z" .

_Extended Backus–Naur Form (EBNF) for PL/0_

The first word of each section is the name of a “syntactic class.”

This is read using the following rules:

1. | means “or, but not both”

2. [ _ ] means an optional item

3. { } means repeat zero or more times

4. Special symbols are enclosed in quote marks

5. A period is used to indicate the end of the definition of a syntactic class
 
