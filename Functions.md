# Functions
## Coding a LittleBit function
Required function prototype: `void function(void** parameters);`

A comparison of a typical function and its generic LittleBit counterpart:

**Typical function**

```
void function(int a, int b)
{
    //do stuff
}
```

**LittleBit counterpart**

```
void function(void** parameters)
{
    //declare all of your actual parameters here!
    int a;
    int b;
    
    //deciphers the parameters
    LilBit::unpack(parameters, a, b);

    //do stuff now 😄 
}
```