

# Invalid Macros:

## Circular References
The following example contains a circular reference in a macro. This is illegal, and the compiler will error.

In file recurse1.pepm
```
% recurse1 0
     %recurse2
```
In file recurse2.pepm
```
% recurse2 0
     %recurse1
```

## Macro Arguments to Passed to other Macros.
Macro arguments ($1, $2, $3 etc) may not be used as arguments for other macros.
