# Internal Header

If you have made it to this page you are obviously very curious since this header file doesn't really affect your programming.

### Purpose

However, the purpose of this header is add a special type of protection to certain methods. By default C++ supports "public", "protected" and "private". In the world of Java there is "package-private", in C# this is known as "internal". The windows world uses `__declspec(dllexport)` for this purpose.

This header adds a macro called "_internal" which serves this purpose.

### How Does It Work

The implementation of this macro is rather simple. Since all objects in the simplex toolkit inherit from object, this header file is included. If this header file is included and the macro `SIMPLEXTK_HPP` is not defined it will `#define` _internal to be the same as public. This way internally all these methods are public.

When a developer uses this dll, it is planned they will just include `#include <simplextk.hpp>` rather than including the individual header files. One of the first things this header does before including all the individual headers is that it's scope guard defines `SIMPLEXTK_HPP`. Since this defined the first time this internal header is called, it will `#define` _internal to mean the same thing as private. This does not cause issues with the compiled library (dll, dylib, so) itself because it was compiled with knowledge these were public. However, if a developer tries to access something they shouldn't, the compiler will tell them that this is private to them.

So essentially it's a little macro magic to add a new level of protection.

### How To Implement

If you use the simplextk-QuickStart script (found in the repo with that name). You will automatically have the header files required to do this. The macro magic happens in the FormattingDecorations.hpp and EndFormattingDorations.hpp files.

Let's look at an example:

```c++
#ifndef MYNAMESPACE_MYCLASS_HPP
#define MYNAMESPACE_MYCLASS_HPP
//Example of all includes
#include <simplextk.hpp>

//Must be the last include
#include "FormattingDecorations.hpp" //Gives internal and other features such as 'in' and 'ownership'

namespace mynamespace
{
    class MyClass
    {
        public:
        MyClass(); //Accessable for everyone

        protected:
        protectedMethod(); //Only derived classes have access

        internal:
        internalMethod(); //Only classes part of the same project/library have access

        private:
        privateMethod(); //Only 'MyClass' has access to this method
    }
}

//Don't forget to call EndFormattingDecorations
#include "EndFormattingDecorations.hpp"
#endif //MYNAMESPACE_MYCLASS_HPP
```

### Example Usage

Example usage can be found on the [Hello World Example!](HelloWorld)