# Welcome to the Rowdy wiki!

This project was given to us by our professor and it has simple syntax. We didn't need to learn how to build the grammar but at least understand how it works so we could implement the interpreter.
It was never required by our professor to use functions but I wanted to challenge myself to go that extra mile.

The code originally would have looked more like this:
```
A := 1 + 6;
B := A - 5
PRINT A, B
.
```
The dot was used to tell the interpreter that the program is done. The variables are dynamically typed and the scope was pretty easy to work out. But I wanted to go a little further and add functions that are statically scoped.

The code below was the original syntax I used. Every file had to end with a period and so I figured it made sense to also have function end with a period. (btw the use of semicolons are optional except when declaring globals)
```
 func main()
   A := 1 + 6;
   B := A - 5
   ->print(A, B) 
 .
 func print(a, b)
   PRINT A, B, "\n";
 .
.
```
By this point I was done with the class project but I still continued to build on Rowdy because it was getting powerful but life got me caught up in other things and I forgot about it until recently. I fixed a few things about it that made the language hard to expand on and scale up. 

I changed the syntax so now the above code would look more like the code below:
```
 func main() {
   A = 1 + 6;
   B = A - 5
   ->print(A, B) 
 }
 // Comments!
 func print(a, b) {
   print A, B, "\n";
 }
```

Here soon I'll be implementing imports and file IO and maybe even hookup Java reflection so that users can just call Java code directly from Rowdy code and even load in run time other Java libraries.

## Rowdy Wiki

### Reserved words
```
if then else fi loop repeat break concat slice strcmp print read return func true false round isset const array
```
no longer used but still part of the language

```then fi repeat```
### Data types
There are only three data types and currently the weakest part of Rowdy :(

* booleans `true` and `false`
* All numbers are treated as doubles `12.0`
* Strings `"Hello World"`

### Print and Read statements

`print "Hello World\n";`

The above statement will print to the console "Hello World" on it's own line.

`read var1;`

The above statement will read from the keyboard and return the input when the user hits enter
`read var1, var2;`

### Variables
All variables are dynamically typed. All variables are statically scoped within a program file (which are global to all functions in the namespace of the file) as well as statically scoped to their functions.

```
func f1(){
  loop p: {
   v1 = 100; // Still belongs to the rest of the scope in f1 and not just the loop
   break
  }
  print v1, "\n"; // v1 still exits even though we are no longer in the scope of the loop
}
```
Demo below shows the variables and their scope
```
func f1(v1){
  v1 = 100;
  print v1, "\n"; // 100
}
func f2() {
  v1 = 12;
  print v1, "\n"; // 12
  ->f1(v1);
  print v1, "\n"; // Still 12
}
```
In order to make sure a variable is set or not you can use the built in function `isset`. isset is a function which returns a boolean. Unlike print or read which are statements and don't return anything.
```
func f1(v1){
  if (isset v1) {
    print v1, "\n";
  }
}
```
Variables can be declared as constant and will be immutable during the lifetime of Rowdy's execution
```
const a = 100 // a is forever immutable until Rowdy finishes
```

### `main` function
Every Rowdy program must have a main function to run. At the moment the interpreter can only bring in one file at a time.

```
func main(){
   // do something
}
```
Parameters come from the command prompt or shell when the interpreter is executed with a Rowdy program file and the program parameters
```
func main(p1, p2, p3){
   // do something
}
```
### Program Execution
In a shell script or a shell use this command
```
java -jar rowdy.jar <program file name> <program parameters>
...
java -jar rowdy.jar change 5.16 10
```
You can also run rowdy without source files by just executing the jar
This will place the interpreter in a continuous execution shell allowing you to enter one or more lines of code and execute them in real time. To terminate the current session type `exit`.

```
java -jar rowdy.jar

var1 = 100 \\
var2 = 400 \\
print var1, " ", var2
100 400


print "Hello!"
Hello!
exit
```

To tell rowdy not to execute the line right away place two backslashes after the line. When a line is entered without the two backslashes all the code is executed as a single line of code
```
f = func() { \\
 return "Multi line code" \\
} // <---- This terminates the entry of code and rowdy will build it, then execute it.
print ->f(), "\n"
Multi line code

```

### Control statements
Rowdy has two common control statements that every language has. ifs and loops except for switches
```
if (bool condition) {
   ...
} else {
   ...
}
```
Parenthesis are optional for the bool condition. I won't go into specifics since this should be self-explanatory

The loop below has a corresponding label or id which can be used to control the sequence with a break statement.
```
loop label: {
  print "Loop Forever?\n";
  break label; // Leave the loop 'label'
}
```
```
loop outer: {
print "Outer\n";
   loop inner: {
     print "Inner\n";
     break outer; // Leave all the loops
   }
}
```
The labels are actually IDs initialized to 0 with the simple loop form `loop x: {}`
You can change the value of the ID while iterating
```
loop x: {
  if (x >= 10) {break}
  x = x + 1;
}
```
### Functions
Each function is statically scoped. Parameters passed to it are pass-by-value. 

```
func myFunc (a, b){
   return a + b;
}
```
To call a function you need to use the arrow symbol (->) in front of the function to tell rowdy to execute it.
```
print ->myfunc(1, 3), "\n"; // Prints 4.0
```

If a function doesn't have a return statement that function will always return a null value, since all functions must
return a value this is just the result if nothing is returned.

Functions can be assigned to variables and act as functions, this lets you setup callbacks

```
func func2(){
  print "Function 2\n";
}
func main(){
  func1 = func2;
  ->func1(); // Actually calls func2's code
}
```

Creating callbacks is also possible with anonymous functions
```
func service(callback){
  ->callback("Hello World!");
}
func main(){
  ->service(func (msg) {
    print "Callback: ", msg, "\n";
  }); 

  // Can also assign anonymous functions to variables
  anonymous = func (msg) {
    print "Hello ", msg, "!\n";
  };
  ->anonymous("Anonymous");
}
```
Functions can recurse but functions like pow or exp, need to be looped as the recursion is similar to how Java will recurse. If the recursion is too deep a stack overflow will occur. 

### Arrays
There are two types of Arrays currently in Rowdy, a normal array and a key-value array.
```
// Build the array [0, 1, 2, 3]
myArray = array(0, 1, 2, 3)

// When building arrays each parameter is an expression, even anonymous function can be stored in arrays
myArray = array("Some value", 10, (concat "This", " and ", "That"))
functions = array(
       func () {
          print "f1"
       }, 
       func () {
          print "f2"
       }); 
```
To build a key-value array:
```
myArray = array("key":"value", "function1": func () {print "func1"} );
```
To access these arrays use the keyword `get`
```
value = get(fromArray, 0); // location 0
anotherValue = get(fromKeyValueArray, "Key");
```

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
print ( concat str4, "\n" ); // Prints "Hello"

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
Rowdy has a built in function `round` which rounds up or down and truncates the rest based on the precision given to the method
```
v1 = 2.34432;
v2 = round v1, 2; // v2 becomes 2.34

v1 = 67.457123123718263
v2 = round v1, 1; // v2 becomes 67.5
v2 = round v1, 9; // v2 becomes 67.457123124
```