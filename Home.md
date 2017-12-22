Welcome to the Rowdy wiki!

The Rowdy language was given to us by our professor and it has simple syntax. We didn't need to learn how to build the grammar but at least understand how it works so we could implement the interpreter.

### Reserved words
`if then else fi loop repeat break concat splice print read return func`

### Print statement

`print "Hello World\n";`

The above statement will print to the console "Hello World" on it's own line.

### main function
Every Rowdy program must have a main function to run. At the moment the interpreter can only bring in one file at a time. Importing is not supported, nor are file streams.

```
func main()
   // do something
.
```
Each function in rowdy is terminated with a period and every Rowdy file is also terminated by a period.

### Control statements
Rowdy has a two common control statements that every language has. ifs and loops.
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
`print ->myfunc(1, 3), "\n"; // Prints 4.0`

If a function doesn't have a return statement that function will always return a null value, since all functions must
return a value this is just the result if nothing is returned.
`print ->noReturn(), "\n"; // Prints null`
