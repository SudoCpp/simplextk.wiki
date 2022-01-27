# Exception

### Purpose

The Exception class is a class that can be thrown with the try-catch mechanism. It is designed to provide the developer with valuable information of what went wrong as well as where in the code it broke. Each exception that uses "Exception" as a base with contain a string called message. It will also contain a string called fileName, an integer called lineNumber, a string called className and a string called methodName.

### Types

Exception.hpp contains a few default types of the Exception class. The base class itself called Exception is built on top of std::exception, so it should be able to add to existing code without a lot of modification. 

IndexOutOfBoundsException is a derrived class for generally used when dealing with indices. 

NotImplementedException is a derrived class that can be used as a placeholder to get code to build so there isn't an "unknown reference" error while compiling. However, if the method is called, it will throw this error so that the code is self-documenting that it hasn't been completed yet.

NullException is a derrived class that can be thrown when dealing with a nullptr. It is probably most useful when interfacting with a C library and the library returns a nullptr when something has gone wrong.

### Instanstiation

The signature to create an instance of an Exception is:

`Exception(const string text, const char* fileName, const int lineNumber, const char* className, const char* methodName)`

Generally fileName, lineNumber and methodName are filled in with the compiler macros that keep track of these things while compiling. For ease of use Exception.hpp comes with a macro called `__ExceptionParams__` which will auto fill these for you, however it will be looking for a macro called `__class__` which is not created by the compiler. Rather you'll need to `#define` it yourself.

Here is an example of how this would name handled in a .cpp file since with PIMPL generally you'll be throwing exceptions from the source rather than the header.

```c++
#include <simplextk.hpp> //global include for all simplex classes

#define __class__ "projectnamespace::example" //define what __class__ should be with a fully qualified name
namespace projectnamespace
{
    example::exampleMethod()
    {
        throw NotImplementedException("This method is not implemented but should be before release.", __ExceptionParams__);
    }
}
#undef __class__ //in a .cpp file this isn't required but it is a good habit so that when working with template implementation in the .hpp file __class__ doesn't throw redefinition errors.
```