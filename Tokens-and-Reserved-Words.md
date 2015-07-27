# 4.0: Tokens and Reserved Words

+-----------+--------------+-------+-------+--------------------------------------------------------------------------+
|  Symbol   |     Name     | Value | Usage |                                                                          |
+-----------+--------------+-------+-------+--------------------------------------------------------------------------+
|           | nulsym       |     1 |       |  n/a                                                                     |
|           | identsym     |     2 |       | used for constant, procedure, and variable names                         |
|           | numbersym    |     3 |       | used for numbers                                                         |
| +         | plussym      |     4 |       | adds                                                                     |
| -         | minussym     |     5 |       | subtracts                                                                |
| *         | multsym      |     6 |       | multiplies                                                               |
| /         | slashsym     |     7 |       | divides                                                                  |
| odd       | oddsym       |     8 |       | test if an expression is odd                                             |
| =         | eqlsym       |     9 |       | constant definition or check is two expressions are equal                |
| <>        | neqsym       |    10 |       | test that two expressions do not equal eachother                         |
| <         | lessym       |    11 |       | tests that left expression is less than right expression                 |
| <=        | leqsym       |    12 |       | tests that left expression is less than or equal to right expression     |
| >         | gtrsym       |    13 |       | tests that left expression is greater than right expression              |
| >=        | geqsym       |    14 |       |  tests that left expression is greater than or equal to right expression |
| (         | lparentsym   |    15 |       | begin factor                                                             |
| )         | rparentsym   |    16 |       | end factor                                                               |
| ,         | commasym     |    17 |       | separates identifiers in declarations                                    |
| ;         | semicolonsym |    18 |       | ends a statement                                                         |
| .         | periodsym    |    19 |       | ends the program                                                         |
| :=        | becomessym   |    20 |       | assigns a value to a variable                                            |
| begin     | beginsym     |    21 |       | begins a block of statements                                             |
| end       | endsym       |    22 |       | ends a block of statements                                               |
| if        | ifsym        |    23 |       | begins if statement, followed by condition                               |
| then      | thensym      |    24 |       | follows then, followed by statement                                      |
| while     | whilesym     |    25 |       | begins while loop, followed by condition                                 |
| do        | dosym        |    26 |       | follows while, followed by statement                                     |
| call      | callsym      |    27 |       | calls a procedure                                                        |
| const     | constsym     |    28 |       | begins a constant declaration                                            |
| var       | varsym       |    29 |       | begins a variable declaration                                            |
| procedure | procsym      |    30 |       | begins a procedure declaration                                           |
| write     | writesym     |    31 |       | prints a value to the screen                                             |
| read      | readsym      |    32 |       | asks the user to enter a value                                           |
| else      | elsesym      |    33 |       | may follow if statements                                                 |
+-----------+--------------+-------+-------+--------------------------------------------------------------------------+

_Tokens and Reserved Words of PL/0_
