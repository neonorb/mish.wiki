# Variables
```
String str ?? declares a string variable with the default value (String.UNDEFINED)
str = 'Hello, World!' ?? sets the value of the variable

String str = 'Hello, World!' ?? declares and sets the value at the same time
```

# Literals
```
Void v = void
String s = 'text'
Integer i = 5 ?? decimal
Integer i = 0xF ?? hexadecimal
Integer i = 0b00001111 ?? binary
Integer i = 017 ?? octal
Integer i = 123_456_789 ?? makes bigger numbers easier to read
Integer i = 5k ?? thousand
Integer i = 5m ?? million
Integer i = 5g ?? billion
Integer i = 5t ?? trillion
Integer i = 5p ?? quadrillion
Integer i = 5e ?? quintillion
Integer i = 5z ?? sextillion
Integer i = 5y ?? septillion
```

# Maths
```
assert 3 + 3 == 6
assert 3 * 3 == 9
assert 3 ** 3 == 27

assert 6 - 3 == 3
assert 9 / 3 == 3
assert 27 // 3 == 4

assert true & true == true
assert true & false == false
assert false & false == false

assert true | true == true
assert true | false == true
assert false | false == false

assert !true == false
```

# Comments
```
==== Header ====

====
Multi line comment. This is useful for documentation on a method or object.
====

?? single line comment

@commented.out(code) ?? creates a warning

@-
commented.out(code)
my(commented.code)
-@ ?? also creates a warning
```
# Functions
Functions accept only one parameter.
```
function foo1 InputType arg -> ReturnType {
    ReturnType ret = ...
    return ret
}

?? calling
InputType in = ...
ReturnType ret = foo1 in
```

You may also use anonymous types in place of `ReturnType` or `InputType`.
```
function foo2 { Type a; Type b } arg -> { Type ra; Type rb } {
    Type a = arg.a
    Type b = arg.b
    return { ra=a; rb=b }
}

?? calling
( Type a=ra, Type b=rb ) = foo2 { a="hello"; b="world" }
```

Now of course, in the function, foo2, you must unpack the input object to do anything with it. This is undesired.

To make this easier, you can use the tuple unpacking syntax (which surprisingly looks exactly like a regular C-style function.
```
function foo3 (Type a, Type b) -> { Type ra; Type rb } {
    return { ra=a; rb=b }
}

?? calling
( Type a=ra, Type b=rb ) = foo2 { a="hello"; b="world" }
```
You can also store references to functions like so:
```
Function<Input, Output> myFunction = foo2
```

# Lists
```
List<Object> list ?? creates a variable that holds a list of Objects

list << Object{ x='hi' } ?? adds a new Object to the list
list[0].x = 'hello' ?? index
assert list[0].x == 'hello'

list[0] >> removed ?? removes the element at index 0 and stores it in a variable
list[0] >> ?? removes the element at index 0 without storing

assert list.size == 0 ?? size property

List<Integer> list1
List<Integer> list2

list1 << 5
list2 = list1 ?? sets the contents of the lists equal, not the lists themselves. Use a binding to bind the contents
list1[0] >>
assert list2[0] == 5
```

# Maps
Maps are very similar to lists.
```
Integer[String] map
map = Integer[String]

map['text'] << 5 // adds the entry 'text':5
map['text'] = 10 // sets the value of the 'text' entry to 10
map['text'] >> i // removes the entry and stores the value in i
```

# Queue
Queues are first in, first out.
```
```

# Stack
Stacks are first in, last out.
```
```

# Bindings
All properties used in a binding will be used as dependencies unless they are prepended with a tilde (`~`). Other reevaluations of the binding will continue to use the old value of tilde variables. Attempting to set the value of a property while it is bound will cause a runtime error.
```
x # y ?? binds x to y
x ## y ?? works bidirectional
x # y + 1 ?? bind x to one more than y
x ## y + 1 ?? works, but the inverse function needs to be available
x, y, z # a ?? bind many properties to one

x # y.z ?? bind x to y.z (if either y or z changes, the binding will be reevaluated)
x # ~y.z ?? bind x to y.z, but y will not be a dependency
x # y.~z ?? y is not a dependency, this is a constant expression
x # ~(y + z) + a ?? put the tilde in front of parenthesis will do what you think
x # 1 ?? any binding without dependencies will cause a warning, you should use equals (=) instead

variable = 5
variable = 'message'
str = 'hello world $x' ?? evaluates x and sets str equal to it
str = 'hello world $(x + 1)' ?? evaluates the expression
str # 'binded string $x' ?? whenever x changes, the binding is re-evaluated
str # '$~x $y' ?? x will be captured and will not change even if y does
str # '$~(x + y) $z' ?? the expression will be captured and will not change even if z does

String str # otherString ?? declare and bind the variable at the same time

x -# ?? unbinds x
x -## y ?? removes bidirectional binding
```
Here are just some examples of tilde variables to confirm your understanding of them :)
```
Integer x = 10
Integer y = 20
String str # '$~x $y'

assert str == '10 20'
x = 11
assert str == '10 20'
y = 21
assert str == '10 21'

List<Number> nums1
List<Number> nums2
nums1 ## nums2 ?? the content of both lists are bound to each other
nums1 << 5
assert nums2[0] == 5

List<Number> nums
List<Integer> ints
nums ## ints // compile-time error, list types must be equal
nums # ints // the contents of nums are bound to the contents of ints
nums << 5 // runtime error, nums is bound to ints
ints << 5
assert nums[0] == 5
```

# Listeners
```
x % (Type new) { ?? listens for changes to x and calls the function with the new value
    println(new)
}

x % (Type old, Type new) { ?? listens for changes to x and calls the function with the old and new values
    println(old)
    println(new)
}

x % { println(it) } ?? listens for changes to x and calls the function with the new value (because no parameters are specified, "it" will automatically be used)

x -% listener ?? removes the listener specified from this property

x %% { println(it) } ?? double % will cause the listener to be called immediately

x + 1 % { println(it) } ?? listens to changes to this binding (with no intermediate property necessary)
```

# Loops
```
while (x) {
    ?? this will execute as long as x evaluates to true
}

for (Integer x : [1..10]) {
    println(x) ?? prints the numbers 1-10
}

for (Integer x : [0..10)) {
    println(x) ?? prints the numbers 0-9
}

for (Type e : list) {
    println(e) ?? prints each element in the list
}

for (Type e, Integer i : list) {
    println('element: $e at index: $i') ?? prints the element and index of each element in the list
}

for (Type key, Type value : map) {
    println('key: $key, value: $value') ?? prints the key and value of each element in the map
}
```

# Booleans
```
Boolean b = y<5 | y==5 | y>5 ?? true when y is less than, equal to, or greater than 5
Boolean b = y &= (<5 | ==5 | >5) ?? true when y is less than, equal to, or greater than 5
Boolean b = str ~= /[\s\S]/ ?? true when y matches the regular expression (in this case it's always true)
```

# Control Flow
```
if (x) {
    ?? executes if x evaluates to true
}

?? only the first option that is true will execute
option (x) [
    1: { println('one') },
    2 | 3: { println('two or three') },
    4 & <5: { println('four and less than 5') }
]

option (x, y) [
    x==1 & y==2: { println('x is 1 and y is 2') },
    x<5 | y>10: { println('x is less than 5 and y is greater than 10') }
]

str = option (y) [ ?? can be used as an expression
    1: { 'one' },
    2: { 'two' },
    3: { 'three' }
]
```

# Objects
```
object MyObject : MySuperObject {
    
}
```

## Immutability & Constants
```
object MyMutableObject {} ?? declares a regular object
immutable object MyImmutableObject {} ?? declares an immutable object, its properties are unable to be changed, and must be declared as immutable

MyMutableObject mmo
```

# Properties
```
object MyObject {
    Integer a(domain:[0..5]) = 0 ?? a must be between 0 and 5 inclusive
    String b(length:(1..5)) = "hi" ?? b must have a length greater than 1, and less than 5
    Object[] c(size:[0..infinity)) ?? c must have a size of 0 to infinity (the default)
    Object[] d(size:[-1..5]) ?? compile-time error as -1 is out of bounds
}
```

# Worker
```
object MyInputObject {
    Integer a;
    Integer b;
}

object MyOutputObject {
    Integer c;
}

worker<immutable MyInputObject, immutable MyOutputObject> MyWorker (immutable MyInputObject input) {
    Integer result = intput.a + input.c
    immutable MyOutputObject output = MyOutputObject( c = result )
    return output
}

---- usage code ----

?? global worker
MyWorker << MyInputObject( a = 5, b = 10 )
          % (MyOutputObject output) { print(output.c) }

?? local worker
MyWorker localWorker = local MyWorker
localWorker % (MyOutputObject output) { print(output.c) }
localWorker << MyInputObject( a = 5, b = 10 )
```