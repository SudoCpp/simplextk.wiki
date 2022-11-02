# string

### Purpose

C++ is a major step up from using `const char*` from C. However, to do many things, you still need to know which function to call from the std library. The `string` class's goal is to make strings as easy as possible to use. Also, since the member functions are defined, autocompletion tools like "intellisense" are able to show you the possible things to use. And really at this point, what's another string class right?

### Creating a new string

There are multiple ways to create a new string. You can create an empty string:

```c++
using namespace simplex; //To keep things condensed in examples
string myStr = string; //Empty string on stack
string* myStr = new string(); //Empty string on the heap
//Or with Braces
string myStr = string{}; //Personally I prefer this because there are always braces
string* myStr = new string{};
```

Also, string can be instantiated with `char*`, `const char*`, `std::string`, and also you can pass in a character with how many times you want it repeated and it will automatically do that for you.

```c++
string fromChars = string{"From Chars"};
std::string cppString = "C++";
string fromCpp = string{cppString};
string repetition = string{'A', 5}; //result is a string with "AAAAA"
string fromLiteral = "My Literal";
```

### From Numbers

If you want to convert a number into a string that can be done with the FromNumber method.

```c++
string fromInt = string::FromNumber(5);
string fromDouble = string::FromNumber(1.2, 1);
float myFloat = 1.23;
string fromFloat = string::FromNumber(myFloat, 2);
//etc.. etc..
```

### To Numbers

If you want to convert a string into a number that can be done with the toNumber method.

```c++
int toInt = string{"5"}.toNumber<int>();
double toDouble = string{"1.2"}.toNumber<double>();
string floatString = "1.3";
float toFloat = floatString.toNumber<float>();
//etc.. etc..
```

### Operators

There are several operators that can be used to with strings.

```c++
string first = "Hello ";
string second = "World!";
string total = first + second;

if (first == "Hello")
{
    //What we expect
}
else
{
   //Shouldn't be here
}
```

`[]` can be used to get a `char` out of a string.

```c++
string first = "Hello";

if (first[0] == 'H')
{
    //What we expect
}
else
{
   //Shouldn't be here
}
```

### Changing Case

Need all upper or lower case? Not an issue.

```c++
string myStr = "make me upper case";
string upperCase = myStr.toUpper(); //result "MAKE ME UPPER CASE"
string lowerCase = upperCase.toLower(); result "make me upper case"
```

### Trimming

Sometimes strings may contain whitespace and it needs to be eliminated. Here are some examples of trimming.

```c++
string before = "    Before";
string after = "After    ";
string both = "   Both   ";

string trimmed = before.trimBeginning(); //trimmed is now "Before"
trimmed = after.trimEnd(); //trimmed is now "After"
trimmed = both.trim(); //trimmed is now "Both"
```

### To other types

If a string needs to be converted to a `char*` or a `std::string` there are methods for that.

```c++
string simplexString = "Value";

char* cString = simplexString.toCString();
std::string stdString = simplexString.toStdSTring();

```