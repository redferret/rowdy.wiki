This project was given to us by our professor and it has simple syntax. We didn't need to learn how to build the grammar but at least understand how it works so we could implement the interpreter.
It was never required by our professor to use functions but I wanted to challenge myself to go that extra mile.

The code originally would have looked more like this:
```
A := 1 + 6;
B := A - 5
PRINT A, B
.
```
The dot was used to tell the interpreter that the program is done. The variables are dynamically typed with just a single global scope. But I wanted to go further and add functions that are statically scoped.

The code below was the original syntax I used. Every file had to end with a period and so I figured it made sense to also have functions end with a period. Semicolons were optional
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
 import "core.rowdy"
 // Equivalent code to the original Rowdy 
 func main() {
   A = 1 + 6;
   B = A - 5
   $println(concat A as int, " ", B as int) // Prints '7 2'
 }

```

Here soon I'll be implementing imports and file IO and maybe even hookup Java reflection so that users can just call Java code directly from Rowdy code and even load in run time other Java libraries.