## Project planning and problem break-down

Rowdy is a simple language and has a simple implementation. However it does not have a way to detect a recursive function. This could be a good way to warn the developer that a function may recurse forever, creating a sequence trap. Similar to a `while true` loop with no break statement. Implement a simple analyzer that should construct a directed graph representation of function calls in a program and determine if that graph is strongly connected or has sub-graphs that are strongly connected. 

In the example image below there is a program that enters always in `main` but it enters an infinite loop once `f1` is called. This program in a non-terminating program.

<img width="288" alt="Screen Shot 2021-08-12 at 9 39 02 AM" src="https://user-images.githubusercontent.com/18402261/129226339-2e071886-3a66-46dd-b2a0-34ddf6bb7099.png">

The image below shows a program that _could_ terminate but there are areas where it may cause a stack overflow as the program continues to execute. (keep in mind that the edges are showing a function call, that means if `f1` calls `f2` the sequence could return back to the original caller. Hence why this program may cause a stack overflow.

<img width="337" alt="Screen Shot 2021-08-12 at 9 40 22 AM" src="https://user-images.githubusercontent.com/18402261/129226571-6854e654-ee19-4bf1-88ac-d2b07ead508a.png">

# A new way to recurse

## Problem statement

Each time a function is executed it is placed on a call stack. Each function has it's own symbol table and this is the issue. The stack itself is just a stack of functions. But this could get too large and memory could be completely eaten after just a few hundred function calls. 

### Solution 1

- Trim off the function having a symbol table. This may be too heavy weighted. 
- Instead of an actual stack of functions, create a `CallStack` that creates `StackFrames`. There will still be a representation of a stack.
- Optimize to find tail-recursive functions

The basic purpose of a call stack is to track where the sequence currently is and to save state to the previous function call. The `StackFrame` would track the sequence by caching variables in a single symbol table with a naming scheme. 
When the program is booted up the first `StackFrame` is created with the `main` function.

Given a variable `v1` declared in a function called `f1`, when `f1` is executed from `main` a new `StackFrame` is created for `f1`, however if for instance `f1` recurses then there won't be another `StackFrame` created, instead the `StackFrame` would keep track of the call number and use it to create new variables the are identified for that frame.

This is fine for normal program execution and some mild recursion but it still can blow up when a recursive function happens.
The analyzer could be used to ID functions that have the last statement as a recursive call. 

This is an example of a non-tail-recursive function because there is a state that needs to be remembered in order to do the full calculation.
```
func factorial(n) {
  if n == 0 { return 1 }
  return n * $factorial(n - 1)
}
```



```
// Defined as a sequence trap, there is no way to escape
func recurse() {
  $recurse()
}

func f1() {
  $f2()
}

func f2() {
  if true {
    $f3()
  }
}

func f3() {
  $f1()
}

// May recurse infinitely and may cause a stack overflow
func recurse(i, to) {
  if i < to {
    $recurse(1, to)
  }
}

// Will not recurse infinitely but will cause a stack overflow
func recurse(i, to) {
  if i < to {
    $recurse(i - 1, to)
  }
}

// Will not recurse infinitely but may cause a stack overflow
func recurse(i, to) {
  if i < to {
    $recurse(i + 1, to)
  }
}

// May recurse for a very long time and may cause a stack overflow
func recurse(p) {
  var1 = rand()
  if var1 > p { 
    $recurse()
  }
}
```