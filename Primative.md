# Primative

A wrapper for primative (numeric) types.

### Purpose

`Primative` is simple wrapper for numberic types. It supports all integer types as well as decimal types. It will perform all the math just as if it were the number itself.

Why does it exist? It exists soley for the purpose that it is derived from `object`. This means if you have a container such as `Array<object>` you may want to store numbers in there as well as other class types. Since numbers are a primative type, the compiler will say they can not go into this array. However, by wrapping them with `Primative` they will then be derived from `object` and will no longer create compiler errors.