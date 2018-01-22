## Overview
This will cover how the interpreter works. We had to develop and implement this without much direction from the professor except for how to write code that would use recursive-decent parsing. I built the interpreter over a year ago for a class project in Principals of Programming Languages so it's a little messy but I managed to clean some of it up. I went above the specs of what was needed (I asked my professor and he said go for it).
I added functions and made them statically scoped with their parameters being pass-by-value.

I've recently decided to continue developing this to stay brushed up on my programming and project management skills. 

### The grammar

Rowdy has a simple grammar layout that is built for recursive-decent-parsing. 

Below is a production rule for a statement list
```Java
new ProductionRule(PRULE_STMT_LIST, 
    new int[]{STATEMENT, STMT_TAIL}),
```
The grammar is composed of these rules packaged into an array called `GRAMMAR` which is later passed to the Language object that builds a rowdy language and is given to the RowdyParseTree to build the parse tree.

`PRULE_STMT_LIST` is the ID for the production rule and `{STATEMENT, STMT_TAIL}` are the IDs for the symbols for this production. For a statement list there are only two non-terminals which have other production rules associated with their expansion.

Below is another example of a production rule. The ordering of the symbol ids is important. 
Here an if-statement has an if followed by an expression (which could contain parenthesis) a statement block and then an else part (which could be empty)

```Java
new ProductionRule(PRULE_IF, 
    new int[]{IF, EXPRESSION, STMT_BLOCK, ELSE_PART}),
```
The statement block expands into the production rule below. (In my mind `{` this is a right curly because it is opened to the right.. I actually will change this in the future because it's confusing)

```Java
new ProductionRule(PRULE_STMT_BLOCK, 
    new int[]{RCURLY, STMT_LIST, LCURLY}),
```
### Non-Terminal production Hints
Each non-terminal has a list of production hints based on the current Terminal (Token) returned by the parser (Tokenizer).
Below is an example for the start of a program.

```Java
new NonTerminal("prog", PROGRAM, 
    new int[][]{{FUNC, PRULE_START}, {ID, PRULE_START}}),
```

The statement block expands into the production rule below. (In my mind `{` this is a right curly because it is opened to the right.. I actually will change this in the future because it's confusing)

```Java
new ProductionRule(PRULE_STMT_BLOCK, 
    new int[]{RCURLY, STMT_LIST, LCURLY}),
```

Based on this non-terminal `PROGRAM` a program can start with a function definition or a global variable assignment.
If the current token is a `FUNC` or even an `ID` the parser is directed to the production rule `PRULE_START`.
This tree expansion continues until the `END` production rule is reached. Below is the rule for ending the parse tree. It contains no symbols and therefore the construction can halt on whatever branch the interpreter is building.
```Java
new ProductionRule(END, new int[]{})
```
That's about it for how the parse tree is built. Executing the parse tree is more advanced and complicated and all the logic is held inside the RowdyParseTree file.