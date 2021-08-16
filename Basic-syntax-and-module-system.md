## Organizing code

The code written in _Nessa_ is organized into **modules**, which are files with code that is supposed to fulfil a certain purpose. This concept is more or less equivalent to modules in the _Rust Language_. These modules can be imported from any other module **as long as there are no cyclic dependencies**. Let's see an example:

```bash
.  
├─ number  
│  ├─ sum.nessa  
│  └─ sub.nessa  
└─ main
   └─ main.nessa
```

Here the file ```main.nessa``` can import the other two modules using the following syntax:

```typescript
import number.sum;
import number.sub;

// The rest of the code goes here
```

Assuming that ```main.nessa``` has been selected as the main module and ```.``` is the execution directory, then these imports will work as intended. There are some other things that also have to be imported **explicitly** (such as _operators_ or _custom tokens_), but these will be discussed when they come up in later sections.

## First steps

As mentioned previously, _Nessa_ is an imperative language, so its code is structured in a procedural manner, with lines of code that are executed from the top to the bottom of the program. These lines can be variable assignments, function calls, definitions, operations, flow control sequences...

We can see an example of a function definition that calculates the square of a given number defined multiple ways:

```typescript
// Standard, full definition
fn square(n: Number) {
    return n * n;
}

// Omitted return (returns tail expression)
fn square(n: Number) { 
    n * n
}

// Lambda expression (with tail expression return)
let square = (n: Number) => { n * n }

// All of them are called the same way
println(square(10)) // Prints "100"
```

As you can see, _Nessa_ is a curly brace based language, so there is no problem with line breaks. Also, _Nessa_ is a **strongly typed** language, but we will see that this is no problem with its modern type system.

The same way we define this, we can use flow control directives in order to create more difficult programs:

```typescript
// Standard, full definition
fn is_prime(n: Number) {
    for i in range(2, n){
        if n % i == 0 {
            return false;
        }
    }
    
    return true;
}

// Using standard functions
fn is_prime(n: Number) {
    return range(2, n).any((i: Number) => n % i == 0);
}
```

We will see these flow control mechanics more in depth in later sections.

## A full example

Let's create a full example. This module will contain functions to crate an array with a range of values:

```typescript
// array_range.nessa

fn range_array(from: Number, to: Number) {
    let res: Array<Number> = [];

    for i in range(from, to) {
        res.push(i)
    }

    return res;
}
```

Now we create a main module and import the function:

```typescript
// main.nessa

import array_range;

println(range_array(0, 10)) // Prints [0, 1, ..., 9]
```

As you can see, this language is very standard for now, so it should be kind of easy to learn how to program using it :)

Next, we will see [how the type system works](https://github.com/Gabie-of-the-Bo/Nessa-Language/wiki/Type-system-and-binding).
