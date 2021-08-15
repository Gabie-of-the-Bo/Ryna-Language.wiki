**_Nessa_** is a _WIP_ programming language with a powerful type system and an extensible syntax. This type system, as it will be shown in later sections, will allow the use of **property types**, which are kind of toned down dependent types that can make code either extremely formal and provably correct or as dynamic as _Typescript_ or _Python_. Since _Nessa_ is an imperative programming language, this is very interesting in order to construct software with certain properties **without using functional programming**, which can sometimes be difficult.

For now, we only have plans to construct a _Nessa_ interpreter, but it could also be compiled in the future if there is enough demand. Feel free to open up an issue or to make a pull request if you feel like you want to collaborate, but this is mainly a passion project for now (this might change once the first release is out). 

_Nessa_ is kind of a mashup of three languages:
* **_Nessa Runtime_**: the main part of the language. It can be executed if the program is well-formed and describes every procedure. It contains a small 
sublanguage called _NDL_ (_Nessa Definition Language_) that is used in order to extend the syntax of the language in some ways.
* **_Nessa Axioms_**: this part allows the user to specify the axioms that control how properties work. This part should be minimal, and only act as basic building blocks for full proofs.
* **_Nessa Proofs_**: as you may have guessed, this is the fully formal part that allows the users to construct proofs for the programs they construct.

We really encourage the reader to learn this language in the very same order that is shown above. In order to do this, we provide a small tutorial with all the basic points of the _Nessa language_. You can see this in the sidebar to the right (start form the top, end at the bottom).

Happy coding ;)