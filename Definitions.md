# Definitions
**bytecode** - compiled code for an interpreter to execute

**LittleBit** - a C++ bytecode interpreter

**small** - a byte of information

**medium** - a short of information

**large** - an integer of information

**SM** - static memory. LittleBit reserves an (implementation dependant) amount of data addresses which are primarily used to point to instances which LittleBit has access to.
These instances are referred to by a static index. Instances can be changed by external code for different reasons; most notably the desire for the bytecode to be context specific!
An address does *not* have to point to an instance, the address can instead be used to convey a value. The reason for this is so that LittleBit can perform logical operations using
the same space. It is also so that a function with access to the LittleBit instance can return a value by setting to a predetermined address

**PS** - parameter selection. LittleBit calls functions by packing SM addresses into this array and passing it as an argument