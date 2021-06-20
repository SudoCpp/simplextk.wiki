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
//Example initialization using const chars
Array<string> fromList{ "string1", "string2"};

//Creating using a preexisting std::vector
std::vector<string> aVector{};
aVector.push_back("string1");
aVector.push_back("string2");
Array<string> fromVector{aVector};

//A native array of char*
char* nativeCharArray[2];
Array<string> fromNativeCharArray{2, nativeCharArray};

//From a native array
string nativeArray[2];
Array<string> fromNativeArray{2, nativeArray};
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

### Adding Data

Adding a value to the end of an array.

```c++
Array<string> myArray{ "Hello", "World" };
myArray.add("Today");
```
```
[0] = "Hello"
[1] = "World"
[2] = "Today"
```

Adding a value at a specific index in an array.

```c++
Array<string> myArray{ "Hello", "World" };
//Using add with an index is like using addAt
myArray.add("Cruel", 1);
```
```
[0] = "Hello"
[1] = "Cruel"
[2] = "World"
```