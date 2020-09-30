This wiki page documents the syntax and specification of toylang.

# Syntax.

### Declaration and assignment.

Variables are declared like so:

```js
myVariable := 123; //declaration
myVariable = "123"; // assignment
```

### If-else

```lua
a := 1;
b := 2;
if a > b  {
  print "a is greater than b";
} elseif b > a {
  print "b is greater than a";
} else {
  print "a and b are equal";
}
```

Note that `print` is a statement and not an I/O library function.

### Looping

```lua
for i = 1, 10 {
  print i;
}

for i = i, 10, 2 {
  print i * 2;
}

k := 0

while k < 10 {
  k++;
  print "the value of i is " + k;
}
```

### Objects. (Key - value pairs)

```lua
person := {
  name: "Bibidi",
  age: 12,
  pet: {
    name: "bobo",
    type: "dog"
  }
}
```

### Functions 

```rs
fn greet(name) {
 print "Hello ! " + name
}
```
Alternative : 

```rs
greet := fn(name) {
  print "Hello ! " + name;
}
```

Functions can also be used as keys to objects

```lua
Greeter := { 
  greet(name) {
   "Hello ! " + name;
 }
}
```
### Interpolation
Strings can be interpolated using `{}`

```js
word := "interpolated" ;
print "this is an {word} string"; //this is an interpolated string
```


