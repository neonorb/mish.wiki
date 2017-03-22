# Variables
```
String str ?? declares a string variable with the default value (String.UNDEFINED)
str = "Hello, World!" ?? sets the value of the variable

String str = "Hello, World!" ?? declares and sets the value at the same time
```

# Literals
```
Void v = VOID
String s = "text"
Integer i = 5 ?? decimal
Integer i = 0xF ?? hexadecimal
Integer i = 0b00001111 ?? binary
Integer i = 0o17 ?? octal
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

# Strings
```
String hello = "Hello" ?? regular string
String helloWorld = "$hello World!" ?? string interpolation
String helloWorld = "$(helloWorld.substring [0..5)) World!" ?? expression inside string interpolation
String multiLine = -"
    |line 1
    |line 2
" ?? each line starts with a pipe (|), it is not included in the string
```
Escape characters:
* `\"` double quote
* `\$` dollar sign
* `\u00A7` §

# Maths
```
assert 3 + 3 == 6 ?? addition
assert 3 * 3 == 9 ?? multiplication
assert 3 ** 3 == 27 ?? exponential

assert 6 - 3 == 3 ?? subtraction
assert 9 / 3 == 3 ?? division
assert 27 // 3 == 3 ?? root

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

#commented.out code ?? creates a warning
# FIXME remember to do this!
```
Sometimes, you want to comment out multiple lines of code:
```
#-
commented.out code
my commented.code
-#

#====
Multi line warning. This is useful for documentation on a bug that needs to be fixed.
====#
```
# Functions
Functions accept only one parameter.
```
Function<Input, Output> foo1 = {
    Input in = @
    Output out = ...
    return out
}

?? calling
Input in = ...
Output ret = foo1 in
```
You can also store references to functions like so:
```
Function<Input, Output> myFunction = foo2
```
For functions that do nothing, you can use the `Void` type:
```
Function<Void, Void> myFunction = ...
myFuncton VOID
```
## Lambda Functions
Lambda Functions allow you to sort of create your own syntactical elements.
```
<IN, OUT> LambdaFunction<OUT, IN, Map<IN, OUT|Function<OUT, Void>>> match = {
    IN in = @.parameter
    Map<IN, OUT> map = @.operation
    OUT|Function<OUT, Void> mapping = map[in]
    if mapping.type == Function<OUT, Void> {
        return ((Function<OUT, Void>)mapping) VOID
    } else {
        return (OUT)mapping
    }
}

Integer x = 2
String str = match x [
    0: "zero",
    1: "one",
    2: "two"
]
assert str == "two"
```

# Lists
Lists are Sming objects. They cannot be referenced from variable to variable, they exist only in the definition. Assigning one list to a variable does not change the reference, instead it calls the `setAllItems` function.
```
List<Object> list ?? creates a variable that holds a list of Objects
List<Object> list = [] ?? same as above
list = [] ?? empties the list

list << { x="hi" } ?? adds a new Object to the list
list[0].x = "hello" ?? index
assert list[0].x == "hello"

Object removed = list[0] >> ?? removes the element at index 0 and stores it in a variable
list[0] >> ?? removes the element at index 0 without storing

assert list.length == 0 ?? length property

List<Integer> list1
List<Integer> list2

list1 << 5
list2 = list1 ?? sets the contents of the lists equal, not the lists themselves. Use a binding to bind the contents
list1[0] >>
assert list2[0] == 5
```

# Maps
Maps are very similar to lists. They are also Sming objects and cannot be referenced.
```
Map<Integer, String> map ?? creates a map
Map<Integer, String> map = [:] ?? same as above
map = [:] ?? empties the map

map["text"] << 5 ?? adds the entry "text":5
map["text"] = 10 ?? sets the value of the "text" entry to 10
i = map["text"] >> ?? removes the entry and stores the value in i
```

# Queue
Queues are first in, first out. They are also Sming objects and cannot be referenced.
```
Queue<Integer> queue = []
queue << 1
queue << 2
queue << 3
Integer x = queue >> ?? 1
Integer x = queue >> ?? 2
Integer x = queue >> ?? 3
```

# Stack
Stacks are first in, last out. They are also Sming objects.
```
Stack<Integer> stack = []
stack << 1
stack << 2
stack << 3
Integer x = stack >> ?? 3
Integer x = stack >> ?? 2
Integer x = stack >> ?? 1
```

# Bindings
All properties used in a binding will be used as dependencies unless they are prepended with a tilde (`~`). Other reevaluations of the binding will continue to use the old value of tilde variables. Setting the value of a property while it is bound will remove the binding and apply the new value.
```
x := y ?? binds x to y
x :=: y ?? works bidirectional
x := y + 1 ?? bind x to one more than y
x :=: y + 1 ?? works, but the inverse function needs to be available
x, y, z := a ?? bind many properties to one

x := y.z ?? bind x to y.z (if either y or z changes, the binding will be reevaluated)
x := ~y.z ?? bind x to y.z, but y will not be a dependency
x := y.~z ?? y is not a dependency, this is a constant expression
x := ~(y + z) + a ?? put the tilde in front of parenthesis will do what you think
x := 1 ?? any binding without dependencies will cause a warning, you should use equals (=) instead

variable = 5
variable = "message"
str = "hello world $x" ?? evaluates x and sets str equal to it
str = "hello world $(x + 1)" ?? evaluates the expression
str := "binded string $x" ?? whenever x changes, the binding is re-evaluated
str := "$~x $y" ?? x will be captured and will not change even if y does
str := "$~(x + y) $z" ?? the expression will be captured and will not change even if z does

String str := otherString ?? declare and bind the variable at the same time

x = 0 ?? unbinds x and sets x equal to zero
```
Here are just some examples of tilde variables to confirm your understanding of them :)
```
Integer x = 10
Integer y = 20
String str := "$~x $y"

assert str == "10 20"
x = 11
assert str == "10 20"
y = 21
assert str == "10 21"

List<Number> nums1
List<Number> nums2
nums1 :=: nums2 ?? the content of both lists are bound to each other
nums1 << 5
assert nums2[0] == 5

List<Number> nums
List<Integer> ints
ints := nums ?? compile-time error, the right side must be a sub-type of the left
nums :=: ints ?? compile-time error, list types must be equal
nums := ints ?? the contents of nums are bound to the contents of ints
ints << 5
assert nums[0] == 5
nums << 5 ?? the binding is removed and the current contents of `nums` is appended a 5
```

# Listeners
Listeners are called immediately upon creation.
```
x % { print @.new }
x % { print @.old }

x % { print @.init } ?? @.init is true when this is the first time calling the listener (old == default, new == current)

x -% listener ?? removes the listener specified from this property

x + 1 % { print @ } ?? listens to changes to this binding (with no intermediate property necessary)

x, y, z % { print "x, y, or z changed" } ?? listens to changes, there is no input
```

# Loops
You can exit the loop at any time with `break`.
```
loop {
  ?? infinite loop
}

loop x {
    ?? this will execute as long as x evaluates to true
}

loop [1..10] {
    print @ ?? prints the numbers 1-10
}

loop [0..10) {
    print @ ?? prints the numbers 0-9
}

loop list {
    print @ ?? prints each element in the list
}

loop map {
    print @ ?? prints each value in the map
}

List<Integer> ints = [1, 2, 3, 4, 5]
List<String> strings = loop ints {
    return @ -> String
}

xloop list {
    print "element: $@.element at index: $@.index" ?? prints the element and index of each element in the list
}

xloop map {
    print "key: $@.key, value: $@.value" ?? prints the value of each element in the map
}

Function<Void, Object> fn = {
    print @
}
loop list fn

loop {
    break ?? exits loop
}

BreakFunction<Void, Void> fn = {
    break ?? using break requires custom function type
}
loop list fn

loop outer:{ ?? labeled block
    loop {
        break outer ?? labeled break
    }
}

BreakFunction<Void, Void> outer = {
    loop {
        break outer
    }
}
loop outer
```

# Booleans
```
Boolean b = y<5 | y==5 | y>5 ?? true when y is less than, equal to, or greater than 5
Boolean b = y &= (<5 | ==5 | >5) ?? true when y is less than, equal to, or greater than 5
Boolean b = str ~= /[\s\S]/ ?? true when y matches the regular expression
```

# Control Flow
```
if x {
    ?? executes if x evaluates to true
} elseif y {
    ?? executes if x == false & y == true
} else {
    ?? executes if x == false & y == false
}

?? only the first option that is true will execute
Integer x = ...
match x [
    1: { print "one" },
    2 | 3: { print "two or three" },
    4 & <5: { print "four and less than 5" }
]

Integer x = ...
String str = match x [ ?? can be used as an expression
    1: "one",
    2: "two",
    3: "three"
]

?? each valid option will execute
String str = ...
matchall str [
    @.contains "Hello": { print "contains 'Hello'" },
    @.contains "World": { print "contains 'World'" }
]

Integer x = 5
List<String> strNums
strNums = matchall x [
    >0: "greater than 0",
    <10: "less than 10"
]
assert strNums == ["greater than 0", "less than 10"]
```

# Objects
```
object MyObject : MySuperObject {
    
}
```

## Immutability & Constants
```
object MyMutableObject {} ?? declares a regular object
object MyImmutableObject(mutate:none) {} ?? declares an immutable object, its properties are unable to be changed, and must be declared as immutable
```

# Properties
```
object MyObject {
    Integer a(range:[0..5]) = 0 ?? a must be between 0 and 5 inclusive
    String b(length:(1..5)) = "hi" ?? b must have a length greater than 1, and less than 5
    List<Object> c(length:[0..infinity)) ?? c must have a length of 0 to infinity (the default)
    List<Object> d(size:[-1..5]) ?? compile-time error as -1 is out of bounds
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

worker<immutable MyInputObject, immutable MyOutputObject> MyWorker {
    Integer result = @.a + @.c
    immutable MyOutputObject output = { c = result }
    return output
}

---- usage code ----

?? global worker
MyWorker << MyInputObject{ a = 5, b = 10 }
          % { print @.c }

?? local worker
MyWorker localWorker = local MyWorker
localWorker % { print @.c }
localWorker << { a = 5, b = 10 }
```

# Contracts
Because Mish does not implement exceptions, instead it uses contracts to guarantee that no errors ever happen.
```
sming object List<T> {
    contract ListContains {
         T object
    }
}
```