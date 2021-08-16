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

## Type binding
