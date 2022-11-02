# Array

### Purpose

Arrays are built on top of the `std::vector` template. However, the Array class is designed to try and make working with arrays as easy as possible. For creating an array of pointers, a true or false must also be passed in upon creation for determining whether you want the array to `delete` all your pointers when the Array is destructing. 

### Notes on Arrays

* Arrays like std::vector are not able to hold references. The Array class is built on top of std::vector, making it compatible with verctor commands if you retrieve the internal std::vector it holds.
* When working with pointers, you can declare that you want to `delete` the pointers it holds as the Array is destructing. Notice, it will call `delete` and not `delete[]` or `free`. This should work most of the time (ie: you are using `new` to create your pointers). If you use `malloc` you will need to manually `free` the memory and you should declare that you want automatic deletion set to `false`.
* If working with pointers, and you want it to `delete` the pointers when the Array is destructing, it will only do this with the original array. For example, if you have an Array with 3 pointers in it, and you are expecting it to destruct. If you pass that Array to a function by value (not by reference), a copy of that array will be made, when that copy goes out of scope at the end of the function, it will *not* delete the pointers in the copy of the Array.

### How to create

Arrays can be created multiple ways. Here are some examples using the type `string`:

```c++
#include <simplextk.hpp>
using namespace simplex; //For condensed code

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

Arrays will work slightly different if the type they are holding is a pointer. While creating you will need to denote whether the Array should take ownership or the pointers it contains or not. If an Array ownership is set to true, when the Array is destructing it will automatically `delete` the contained pointers. 

```c++
#include <simplextk.hpp>
using namespace simplex; //For condensed code

//By denoting true, we are indicating that contents should be deleted
Array<string*> cotainsPointers{true};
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

Adding arrays together is also possible.

```c++
Array<string> array1 { "object1", "object2" };
Array<string> array2 { "object3", "object4" };
array1.add(array2);
```
```
[0] = "object1"
[1] = "object2"
[2] = "object3"
[3] = "object4"
```

### Removing Data

To clear out an entire array you can use the clear method.

```c++
Array<string> array{ "value1", "value2" };
array.clear();
```

To remove a specific item from an array you can either use `remove` or `removeAll` to remove multiples.

```c++
Array<string> array{ "value1", "value2" };
array.remove("value1");
```
```
[0] = "value2"
```

To remove an item at a specific index you can use `removeAt`.

```c++
Array<string> array{ "value1", "value2" };
array.removeAt(0);
```
```
[0] = "value2"
```

If your Array contains pointers, you will need to also include whether or not to delete the pointer.

```c++
string* myString = new string{"Test Value"};
Array<string* > array{true};
//Example 1, remove and delete
array.removeAt(0, true);
//Example 2, remove but don't delete (deleting must be manually done now.)
array.removeAt(0, false);
```


### Arranging Data

Example array of data.

```c++
Array<int> array{ 0, 1, 4, 5, 3, 6, 2};
```

Reversing data.

```c++
array.reverse();
```
```
[0] = 2
[1] = 6
[2] = 3
[3] = 5
[4] = 4
[5] = 1
[6] = 0
```

Sorting data.

```c++
array.sort();
```
```
[0] = 0
[1] = 1
[2] = 2
[3] = 3
[4] = 4
[5] = 5
[6] = 6
```

Reverse sorting data.

```c++
array.reverseSort();
```
```
[0] = 6
[1] = 5
[2] = 4
[3] = 3
[4] = 2
[5] = 1
[6] = 0
```

### Looping Through Data

Using a classic `for` loop.
```c++
Array<string> array{ "value1", "value2", "value3" };
int arraySize = array.size();
for(int loop = 0; loop < arraySize; loop++)
    Console::WriteLine(array[loop]);
```

Outputs

```
value1
value2
value3
```

Using a range based `for` loop.
```c++
Array<string> array{ "value1", "value2", "value3" };
for(string value : array)
    Console::WriteLine(value);
```

Outputs

```
value1
value2
value3
```

### Stack Based Methods

Adding a value to the end of an array.

```c++
Array<string> array{};
array.push("value1");
array.push("value2");
```
```
[0] = "value1"
[1] = "value2"
```

Removing a value off the end of an array.

```c++
Array<string> array{ "value1", "value2" };
array.pop();
```
```
[0] = "value1"
```

Remove a value off the end of an array and getting that value. 

```c++
Array<string> array{ "value1", "value2" };
string returnValue = array.pop(true);
```
```
array[0] = "value1"
returnValue = "value2"
```

### Looking at Contents

Determining if an array contains an item.

```c++
Array<int> array{ 1, 2 };
bool test1 = array.contains(1);
bool test2 = array.contains(0);
```
```
test1 = true;
test2 = false;
```

Counting number of items in an array.
```c++
Array<int> array{ 1, 2, 1 };
int test1 = array.containsCount(1);
```
```
test1 = 2;
```

Locating an index based on the start of an array.
```c++
Array<int> array{ 1, 2, 1 };
int test1 = array.indexOf(1);
```
```
test1 = 0;
```

Locating an index based on the end of an array.
```c++
Array<int> array{ 1, 2, 1 };
int test1 = array.lastIndexOf(1);
```
```
test1 = 2;
```

### Partial Arrays

Getting items from an index to the end.
```c++
Array<int> array{ 1, 2, 3, 4 };
Array<int> test1 = array.getPartialArray(1);
```
```
test1 = { 2 , 3, 4 };
```

Getting items from an index with a certain number of elements.
```c++
Array<int> array{ 1, 2, 3, 4 };
Array<int> test1 = array.getPartialArray(1, 2);
```
```
test1 = { 2 , 3 };
```

### To and From the std library

Creating an array from a vector.

```c++
std::vector<string> aVector{};
aVector.push_back("string1");
aVector.push_back("string2");
Array<string> fromVector{aVector};
```

Converting a vector to an array.

```c++
std::vector<string> aVector{};
aVector.push_back("string1");
aVector.push_back("string2");

Array<string> test = Array<string>::FromVector(aVector);
```

Converting an array to a vector.

```c++
Array<string> array{ "string1", "string2" };

std::vector<string> test = Array<string>::ToVector(array);
```