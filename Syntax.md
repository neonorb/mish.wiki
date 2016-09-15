# Bindings
```
x # y // binds x to y
x ## y // works bidirectional
x # y + 1 // compile time error as the expression doesn't evaluate to a property
x # ~(y + 1) // binds x to one more than y (works for all operators)
x ## y + 1 // compile-time error
x, y, z # a // bind many properties to one

x # y.z // bind x to z contained in the current value of x
x # y~z // bind x to the path of z (if y changes, x will be re-bound to the new value of z)

variable = 5
variable = 'message'
str = 'hello world $variable' // evaluates variable and sets str equal to it
str # 'binded string $variable' // whenever variable changes, the binding is re-evaluated

x -# // unbinds x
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
```