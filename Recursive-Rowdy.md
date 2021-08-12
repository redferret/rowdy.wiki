## Project planning and problem break-down

Rowdy is a simple language and has a simple implementation. However it does not have a way to detect a recursive function. This could be a good way to warn the developer that a function may recurse forever, creating a sequence trap. Similar to a `while true` loop with no break statement. Implement a simple analyzer that should construct a directed graph representation of function calls in a program and determine if that graph is strongly connected or has sub-graphs that are strongly connected. 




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