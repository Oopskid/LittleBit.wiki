# Compiler (in progress)

## Intended Use
The LittleBit compiler is intended to act as a middleman between formatted code and bytecode instructions. This compiler is *not required* to run LittleBit programs however it is recommended as it provides type safety where the bytecode does not. *Bypass the compiler only if you know what you are doing and you require extra liberty in the composition of your programs*!

Since the compiler does not understand the *exact* format of the code you provide, you will have to interpret and interface the relevant information to the compiler. The compiler will handle the rest including: error detection; type safety; instruction optimisation; and compilation.

## Type Declaration
* All types must be declared to the compiler before referenced. This includes:-
  * function declarations
  * variable declarations
  * type aliases
* Type aliases **must** be like-for-like. Such as:-
  * polymorphism
  * absolute aliases (e.g. `unsigned int = size_t`)
  * where a *direct* conversion between types is guaranteed (e.g. `char[sizeof(int)] = int`)