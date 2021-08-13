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
## Function Declaration
* Functions must be declared to the compiler before referenced
* Functions cannot have a like-for-like counterpart. Counterparts are when all of the following is true:-
  * Function names are identical
  * There are the same number of parameters
  * Parameter types are fundamentally the same
  * Parameters follow the same logical order
* While the same function can technically have multiple unique declarations, it is strongly advised against. In any case, the programmer is responsible for ensuring the function is capable of what was declared
* Functions cannot contain more parameters than the parameter limit