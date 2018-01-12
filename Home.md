# Welcome to the Rowdy wiki!

The Rowdy language was given to us by our professor and it has simple syntax. We didn't need to learn how to build the grammar but at least understand how it works so we could implement the interpreter.
It was never required by our professor to use functions and make them statically scoped. I picked static scope because I like static scopes over dynamic scopes.

### Reserved words
`if then else fi loop repeat break concat slice strcmp print read return func true false round`

### Data types
There are only three data types

* booleans `true` and `false`(technically they are defined as constants with the values true = 1 and false = 0)
* All numbers are floats `12.0`
* Strings `"Hello World"`

### Print and Read statements

`print "Hello World\n";`

The above statement will print to the console "Hello World" on it's own line.

`read var1;`

The above statement will read from the keyboard and return the input when the user hits enter
`read var1, var2;`

### Variables
All variables are dynamically typed and don't need to be initialized. All variables are statically scoped within a program file (which are global to all functions in the namespace of the file) as well as statically scoped to their functions.

```
func f1()
  loop p:
   v1 = 100; // Still belongs to the rest of the scope in f1 and not just the loop
   break
  repeat
  print v1, "\n"; // v1 still exits even though we are no longer in the scope of the loop
.
```
Demo below shows the variables and their scope
```
func f1(v1)
  v1 = 100;
  print v1, "\n"; // 100
.
func f2()
  v1 = 12;
  print v1, "\n"; // 12
  ->f1(v1);
  print v1, "\n"; // Still 12
.
```

### `main` function
Every Rowdy program must have a main function to run. At the moment the interpreter can only bring in one file at a time. Importing is not supported, nor are file streams.

```
func main()
   // do something
.
```
Parameters come from the command prompt or shell when the interpreter is executed with a Rowdy program file and the program parameters
```
func main(p1, p2, p3)
   // do something
.
```
Each function in rowdy is terminated with a period and every Rowdy file is also terminated by a period.

### Program Execution
In a shell script or a shell use this command
```
java -jar rowdy.jar <program file name> <program parameters>
...
java -jar rowdy.jar change 5.16 10
```

### Control statements
Rowdy has two common control statements that every language has. ifs and loops except for switches
```
if (<bool condition>) then
   ...
else
   ...
fi
```
Parenthesis are optional for the bool condition. I won't go into specifics since this should be self-explanatory

Loops are a bit more complex than the if-statement
The loop below has a corresponding label or id which can be used to control the sequence with a break statement.
```
loop label:
  print "Loop Forever?\n";
  break label; // Leave the loop 'label'
repeat
```
```
loop outer:
print "Outer\n";
   loop inner:
     print "Inner\n";
     break outer; // Leave all the loops
   repeat
repeat
```

### Functions
Rowdy supports functions. Each function is statically scoped and contains it's own symbol table. Parameters passed to it are pass-by-value only. However, you can assign a function to another function (we'll look at that later).

```
func myFunc (a, b)
   return a + b;
.
```
To call a function you need to use the arrow symbol (->) in front of the function to tell rowdy to execute it.
```
print ->myfunc(1, 3), "\n"; // Prints 4.0
```

If a function doesn't have a return statement that function will always return a null value, since all functions must
return a value this is just the result if nothing is returned.
```
func noReturn ()
  // do something then don't return anything
.
func main()
  nullValue = ->noReturn();
  print nullValue, "\n"; // Rowdy will crash if you try to directly print a null from a function call
.
.
```

One last interesting thing Rowdy can do with functions is you can assign functions to other functions which act as pointers. This was not an intentional feature but a result of how the interpreter works. When you define a function
that function is placed in the symbol table. The value is the node of the parse tree that contains the function's code and parameters. If you assign a function to another function the value is the function. When you call (->) a function with the arrow the interpreter finds in the symbol table the id or the name of the function and executes it's code using the value in the table. Any code originally in a function will be lost if not preserved. For instance if func1 had a print statement, unless preserved by another definition, the code is overwritten during the assignment `func1 = func2;`
```
func func1(). // Define func1 as a function
func func2()
  print "Function 2\n";
.
func main()
  func1 = func2;
  ->func1(); // Actually calls func2's code
.
.
```
Parameters don't need to be defined at first

```
func func1(). // Define this as a function, parameters are not needed
func func2(a, b)
  print "Function adds ", a, " and ", b, " to get: ", a + b, "\n";
.
func main()
  func1 = func2;
  ->func1(2, 8);
.
.
```

Functions can recurse but functions like pow or exp, need to be looped as the recursion is similar to how Java will recurse. If the recursion is too deep a stack overflow will occur. 


### String manipulation
The language comes with a few string statements that can be useful, such as `concat`, `slice`, and `strcmp`
```
print concat "These are ", "Concatenated", "\n";
print "These are ", "Concatenated", "\n"; // Equivalent to the above line

str1 = "Hello ";
str2 = "World!\n";
		
str3 = concat str1, str2;
print str3;

// Slicing Strings
str4 = slice str3, 0, 5; // [0, 5)
print concat ( str4, "\n" ); // Prints "Hello"

// Selection with variables
v1 = 0; v2 = 5;
str4 = slice str3, v1, v2; // [0, 5)
print ( concat str4, "\n" );
```
### Arithmetic
Right now, all numbers are floats and treated as such. When initialized to say 5 it will remain a whole integer until used in an expression.

```
print 1 + 4 ^ (5 - 2), "\n"; // Evaluates to 1 + 4 ^ 3 => 1 + 64 => 65.0
print (1 + 4) ^ (5 - 2), "\n"; // Evaluates to 5 ^ 3 => 125.0
print 5 % 10 + 1; // Evaluates to 6.0
```
Rowdy has a built in function called round which rounds up or down and truncates the rest based on the precision given to the function.
```
v1 = 2.34432;
round v1, 2; // v1 becomes 2.34

v1 = 67.457123123718263
round v1, 1; // v1 becomes 67.5
round v1, 9; // v1 becomes 67.457123124
```