## Types in _Nessa_

_Nessa_'s type system has already been described as **strong** and **flexible**, but we have not taken a deep look into it. This language allows the programmer to use the following types:
* **<u>Basic types</u>**: simple types such as ```Number``` or ```String```. Any variable of these types contains a **direct value** with its features.
* **<u>Constant references</u>**: such as ```&Number``` or ```&String```. Any variable of these types contains an **indirect value**, which is kind of a smart pointer to a direct value. Every value in _Nessa_ is **reference-counted**, so you don't have to worry about lifetimes. The language does not allow having references to other references.
* **<u>Mutable references</u>**: such as ```&&Number``` or ```&&String```. Any variable of these types contains an **indirect value** whose value **can be modified** directly. The rest is the same as constant references.
* **<u>Algebraic types</u>**: these come from functional languages. They are types that are formed by combining other types. These combinations can be either of these:
  * **<u>Or types</u>**: such as ```Number | String```. Any variable of these types contain any of the or-separated subtypes.
  * **<u>And types</u>**: such as ```(Number, String)```. It works as a tuple with elements of the given types, in order.
* **<u>Parametric types</u>**: such as ```Array<Number>``` or ```Map<Number, String>```. They are types that have other types as "parameters" in order to instantiate another type.
* **<u>Wildcard type</u>**: type that can contain **every value**. Written as ```*```. It is used as ```any``` would in any gradually typed languages.
* **<u>Empty type</u>**: type that can contain **no value at all**. Written as ```()```. It is used as ```void``` would in any other imperative language.

These types can be combined in any way you imagine:

```typescript
let a: &Number;
let b: String | &&Number;
let c: Array<*>;
let d: Map<String, (String, Number)>;
let e: &&(*, Array<Number | String>);
```

## Type binding

One question you might already have is "does a value have to be the exact type of a variable in order to be able to be assigned to it?". The answer is _not exactly_. These are the rules for type binding:

* A value of any type can be bound to a variable of the exact same type.
* A basic type can be bound to a variable of the same type:

  ```typescript
  let a: Number = 5;   // Ok
  let b: &Number = &5; // Ok
  let b: &&* = &&5;    // Ok
  let b: String = 7;   // Error
  ```

* A reference can be bound to any reference of the same kind to a value to which it is bindable:

  ```typescript
  let value: Number = 5;

  let a: &&Number = &&value; // Ok
  let b: &Number = &value;   // Ok
  let c: &* = &value;        // Ok
  let c: &String = &value;   // Error, Number is not bindable to String
  let c: &&Number = &value;  // Error, a constant reference cannot be bound to a mutable one
  ```

* A value can be bound to a variable with an **or type** if and only if it is bindable to any of its subtypes:

  ```typescript
  let a: Number | String = 5;      // Ok
  let b: Number | String = "Test"; // Ok
  let c: Number | String = [];     // Error
  ```

* A value can be bound to a variable with an **and type** if and only if it is of another **and type** with the same number of types and every subtype is bindable to the corresponding target subtype:

  ```typescript
  let a: (Number, String) = (5, "a");     // Ok
  let b: (&Number, String) = (&5, "a");   // Ok
  let c: (Number, &&String) = (5, &&"a"); // Ok
  let d: (Number, String) = (5, 100);     // Error, the second Number cannot be bound to String
  ```

* A value can be bound to a variable with a **template type** if and only if it is bindable to the unparametered type and every parameter is bindable as if it were an and type:

  ```typescript
  let a: Array<Number> = [5];        // Ok
  let a: Array<&String> = [&"a"];    // Ok
  let a: Array<&&*> = [&&5, &&"5"];  // Ok
  let a: Array<String> = [6];        // Error, Number cannot be bound to String
  ```

* Every value can be bound to a variable of the wildcard type:

  ```typescript
  let a: * = 5;      // Ok
  let b: * = "test"; // Ok
  let c = [];        // Ok, the wildcard type is assigned to a variable if the type is omitted
  ```

In any other case, you cannot bind the value to a variable unless you transform the data.

Now that we already know how types work in _Nessa_, let's see how [custom operators and overloads work](https://github.com/Gabie-of-the-Bo/Nessa-Language/wiki/Custom-operators-and-function-overloads).