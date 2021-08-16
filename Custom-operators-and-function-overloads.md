## Function overloads

As we have already seen, _Nessa_ allows the programmer to define custom functions, just as most programming languages. We can see an example below:

```typescript
multiply(a: Number, b: Number) {
    return a * b;
}
```

Alternatively, we can omit the return keyword if we want to return the value that the **last line of code returns** (also called **tail expression**):

```typescript
multiply(a: Number, b: Number) {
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
sum(a: Number, b: Number) {
    return a + b;
}

// Second overload, no problem here
sum(a: String, b: String) {
    return a + b;
}

// Third overload
// This definition subsumes the second one, so it cannot be defined
// This means that every set of arguments that matches the second overload's parameters also matches this one's
sum(a: Number | String, b: String) {
    return String(a) + b;
}
```

These subsumptions can also happen the other way:

```typescript
// First overload
test(a: *) {
    // Some procedure
}

// Second overload
// This definition is subsumed by the previous one, so it cannot be defined
test(a: Number) {
    // Some procedure
}
```

However, this does not mean that there is no ambiguity at all. If the interpreter decides there is an ambiguity with a function call, then it will raise an error:

```typescript
// First overload
test(a: Number | String) {
    // Some procedure
}

// Second overload
test(a: String | Bool) {
    // Some procedure
}

test(5)    // No problem, we use the first overload
test(true) // No problem, we use the second overload
test("a")  // Error, either of them could work
```

Having all these cases in mind, we can take a look at the operators.

## About operators