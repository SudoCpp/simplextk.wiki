# Array

### Purpose

Arrays are built on top of the `std::vector` template. However, the Array class is designed to try and make working with arrays as easy as possible.

### How to create

Arrays can be created multiple ways. Here are some examples using the type `string`:

```c++
#include <Array.hpp>
#include <string.hpp>
using namespace simplex; //For easier reading

Array<string> emptyToStart{};
Array<string> fromList{ "string1", "string2"};
std::vector<string> aVector{};
Array<string> fromVector{aVector};
```

### Accessing Data

There are two ways to access data and/or modify it.

```c++
Array<string> myArray{ "string1", "string2" };
myArray[0] = "Hello";
myArray.at(1) = "World";
string result = myArray.at(0) + " " + myArray[1];
//result equals "Hello World"
```