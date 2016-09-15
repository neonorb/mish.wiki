# Variables
```
String str // declares a string variable with the default value (String.UNDEFINED)
str = 'Hello, World!' // sets the value of the variable

String str = 'Hello, World!' // declares and sets the value at the same time
```

# Comments
```
-- Header --

--
Multi line comment. This is useful for documentation on a method or object.
--

// single line comment

# commented.out(code) // creates a warning
```

# Bindings
All properties used in a binding will be used as dependencies unless they are prepended with a tilde (`~`). Attempting to set the value of a property while it is bound will cause a runtime error.
```
x # y // binds x to y
x ## y // works bidirectional
x # y + 1 // bind x to one more than y
x ## y + 1 // works, but the inverse function needs to be available
x, y, z # a // bind many properties to one

x # y.z // bind x to y.z (if either y or z changes, the binding will be reevaluated)
x # ~y.z // bind x to y.z, but y will not be a dependency
x # ~(y + z) + a // put the tilde in front of parenthesis will do what you think
x # 1 // any binding without dependencies will cause a warning, you should use equals (=) instead

variable = 5
variable = 'message'
str = 'hello world $x' // evaluates variable and sets str equal to it
str = 'hello world $(x + 1)' // evaluates the expression
str # 'binded string $x' // whenever variable changes, the binding is re-evaluated
str # '$~x $y'
str # '$~(x + y) $z'

String str # otherString // declare and bind the variable at the same time

x -# // unbinds x
x -## y // removes bidirectional binding
```

# Listeners
```
x % (Type new) { // listens for changes to x and calls the function with the new value
    println(new)
}

x % (Type old, Type new) { // listens for changes to x and calls the function with the old and new values
    println(old)
    println(new)
}

x % { println(it) } // listens for changes to x and calls the function with the new value (because no parameters are specified, "it" will automatically be used)

x -% listener // removes the listener specified from this property

x %% { println(it) } // double `%` will cause the listener to be called immediately

x + 1 % { println(it) } // listens to changes to this binding (with no intermediate property necessary)
```