## Function overloads

As we have already seen, _Nessa_ allows the programmer to define custom functions, just as most programming languages. We can see an example below:

```typescript
fn multiply(a: Number, b: Number) {
    return a * b;
}
```

Alternatively, we can omit the return keyword if we want to return the value that the **last line of code returns** (also called **tail expression**):

```typescript
fn multiply(a: Number, b: Number) {
    a * b
}
```

As a last alternative, we can define functions as **lambda expressions**, which are bound to variables:

```typescript
let multiply = (a: Number, b: Number) => {
    a * b
}
```

All these are **functionally equivalent**, but there is a difference: a lambda expression cannot have different **overloads**. An overload is defined as a function whose name is the same as the name of another function, but whose parameters differ in some way. _Nessa_ allows arbitrary overloads, but forbids **subsumption** and **ambiguity**. let's see an example:

```typescript
// First overload
fn sum(a: Number, b: Number) {
    return a + b;
}

// Second overload, no problem here
fn sum(a: String, b: String) {
    return a + b;
}

// Third overload
// This definition subsumes the second one, so it cannot be defined
// This means that every set of arguments that matches the second overload's parameters also matches this one's
fn sum(a: Number | String, b: String) {
    return String(a) + b;
}
```

These subsumptions can also happen the other way:

```typescript
// First overload
fn test(a: *) {
    // Some procedure
}

// Second overload
// This definition is subsumed by the previous one, so it cannot be defined
fn test(a: Number) {
    // Some procedure
}
```

However, this does not mean that there is no ambiguity at all. If the interpreter decides there is an ambiguity with a function call, then it will raise an error:

```typescript
// First overload
fn test(a: Number | String) {
    // Some procedure
}

// Second overload
fn test(a: String | Bool) {
    // Some procedure
}

test(5)    // No problem, we use the first overload
test(true) // No problem, we use the second overload
test("a")  // Error, either of them could work
```

Having all these cases in mind, we can take a look at the operators.

## About operators

In _Nessa_ we have three types of operators:
* **<u>Unary</u>**: they transform **one** operand. There are two types:
  * **<u>Prefix</u>**: they are placed **before** the operand. An example would be the negation operator ```!```.
  * **<u>Postfix</u>**: they are placed **after** the operand. An example would be the increment operator ```++```.
* **<u>Binary</u>**: they act on **two** operands. An example would be the addition operator ```+```.
* **<u>N-ary</u>**: they act on **two or more** operands. An example would be the call operator ```()```. These are always represented as enclosing operators in this language: ```arg_1(arg_2, arg_3, ..., arg_n)```

All of these can be defined in nessa using the following syntax:

```typescript
unary prefix operator "~";
unary postfix operator "!";
binary operator "<=>";
nary operator "`" to "´";
```

And, of course, you can define its overloads with this syntax (this includes predefined operators):

```typescript
op ~(a: Number) {
  return a + 1;
}

op (a: Number)! {
  return a + 1;
}

op (a: Number) <=> (b: Number) {
  if a < b {
    return -1;
  }
  
  if a > b {
    return 1;
  }
  
  return 0;
}

op (a: Number) `(b: Number, c: Number)´ {
  return a + b * c; // This one is pretty much made up
}
```

The same subsumption and ambiguity rules apply to these definitions.

Once this is cleared up, let's take a look into [custom classes](https://github.com/Gabie-of-the-Bo/Nessa-Language/wiki/Custom-classes-and-casts). 