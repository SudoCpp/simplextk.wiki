# Tuple

### Purpose

The goal of `Tuple` is to wrap the C++ std::tuple so that methods come directly from tuple rather than having to remember to look up what std functions work with tuples. In the future, hopefully there will be more that it can do as well.

### Code Samples

```c++
Tuple<int, string, float> tuple{ 123, "abc", 3.14 };

int integer = tuple<0>.at();
// integer now equals 123;

tuple<1>.at("def");
// second value in tuple now changed to "def"

int intVal = 0;
string strVal = "";
float floatVal = 0.0;

tuple.getAll(intVal, strVal, floatVal);
// intVal = 123, strVal = "def", floatVal = 3.14
```