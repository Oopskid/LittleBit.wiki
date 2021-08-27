# Instruction Set
## Program Features
[0] `END`
> Indicates the end of the program. i.e. `return`

## Branches and Jumps
[1] `HOPFORWARD(small offset)`
> Moves the current program position forward by `offset` number of bytes

[2] `HOPBACK(small offset)`
> Moves the current program position backward by `offset` number of bytes

[3] `JUMP(large pos)`
> Sets the program position to the byte indicated by `pos`

[4] `BNZ(small id, large pos)`
> Checks the SM value (of the address) at `id` and sets the program position to `pos` *if and only if* the address is *not* zero

[5] `BOZ(small id, large pos)`
> Checks the SM value (of the address) at `id` and sets the program position to `pos` *if and only if* the address *is* zero

[6] `BNE(small id, large pos)`
> Checks the SM value (of the address) at `id` and sets the program position to `pos` *if and only if* the address is -ve under twos complement

[7] `BPO(small id, large pos)`
> Checks the SM value (of the address) at `id` and sets the program position to `pos` *if and only if* the address is +ve under twos complement

## Function Calls
[8] `SFUNC(small id, small[] params)`

[9] `MFUNC(medium id, medium[] params)`

[10] `LFUNC(large id, large[] params)`
> Calls the registered function at `id` with the SM parameters referenced by IDs `params`. The amount listed in `params` *must* match the expected number of parameters as registered with the function

## Logic
[11] `CNE(small flagId, small valueId)`
> Sets the SM value (of the address) at `flagId` to indicate if the SM value at `valueId` is -ve under twos complement

[12] `CPO(small flagId, small valueId)`
> Sets the SM value (of the address) at `flagId` to indicate if the SM value at `valueId` is +ve under twos complement

## Logical Arithmetic
[13] `ADD(small destId, small valueId)`
> Adds the SM value (of the address) at `valueId` to `destId` under twos complement, setting the result to `destId`

[14] `SUB(small destId, small valueId)`
> Subtracts the SM value (of the address) at `valueId` from `destId` under twos complement, setting the result to `destId`

[15] `MUL(small destId, small valueId)`
> Multiplies the SM value (of the address) at `valueId` with `destId` under twos complement, setting the result to `destId`

[16] `DIV(small destId, small valueId)`
> Divides the SM value (of the address) at `destId` by `valueId` under twos complement, setting the result to `destId`

[17] `AND(small valueId, small maskId)`
> Masks the SM value (of the address) at `valueId` with `maskId` using logical AND, setting the result to `destId`

[18] `OR(small valueId, small setId)`
> Sets the bits of the SM value (of the address) at `valueId` using `setId` by logical OR

[19] `XOR(small valueId, small switchId)`
> Conditionally flips the bits of the SM value (of the address) at `valueId` according to `switchId` using logical XOR

[20] `LSH(small valueId, small shiftId)`
> Shifts the bits of the SM value (of the address) at `valueId` leftwards, by `shiftId` amount using the shift operation

[21] `RSH(small valueId, small shiftId)`
> Shifts the bits of the SM value (of the address) at `valueId` rightwards, by `shiftId` amount using the shift operation

[22] `MOD(small valueId, small divId)`
> Divides the SM value (of the address) at `valueId` by `divId`, setting the remainder of the operation to `valueId`

[23] `NOT(small valueId)`
> Performs logical NOT on the SM value (of the address) at `valueId`

[24] `INC(small valueId)`
> Increments the SM value (of the address) at `valueId`

[25] `DEC(small valueId)`
> Decrements the SM value (of the address) at `valueId`

## Memory Manipulation
[26] `LDI(small valueId, large constant)`
> Sets the SM value (of the address) at `valueId` to the value `constant`

## Possible Instructions to Implement

[?] `ADDC(small id, small idConstant)`
> Adds the constant value at `idConstant` to the SM value at `id`, overwriting the value at `id` in the process

[?] `SUBC(small idFirst, small idConstant)`
> Subtracts the constant value at `idConstant` from the SM value at `idFirst`, overwriting the value at `idFirst` in the process

[?] `MULC(small id, small idConstant)`
> Multiplies the constant value at `idConstant` with the SM value at `id`, overwriting the value at `id` in the process

[?] `CPY(large dest, large from)`
> Copies the SM value (of the address) at `from` to the SM value at `dest`

[?] `CRITSTART`
> Signals the beginning of a critical section of code. Locks the shared mutex. Used for parallel processing capabilities

[?] `CRITEND`
> Signals the end of a critical section of code, releasing the shared mutex