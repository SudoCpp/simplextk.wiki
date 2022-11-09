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

Let's see how this would work in a program. This is a more detailed example of it by going through the steps one at a time, more like a tutorial.

First, we will get the script for quick starting:

```bash
git clone https://github.com/SudoCpp/simplextk-QuickStart.git
```

Next we will run that script:

```
+---------------------------------------------------+
|             Simplex TK Project Creator            |
+---------------------------------------------------+

Checking to see if prerequisites exist...
git: found
cmake: found
ninja (optional): found
VS Code (optional): found

What is the name of your project? (None) 
InternalExample
Do you want your project to be compiled statically? (Y/n) 
y
Do you want initialize a git repository? (Y/n) 
n
```

Now there will be a project that has a tree like this:

![InternalExample project Tree](images/InternalProjectTree.png)

First we will create a header simliar to above and put it in `include/Testing.hpp`:

```c++
#ifndef INTERNALEXAMPLE_TESTING_HPP
#define INTERNALEXAMPLE_TESTING_HPP

#include <simplextk.hpp>

#include "FormattingDecorations.hpp"

namespace internalexample
{
    class Testing
    {
        public:
            Testing();
            void displayHelloWorld();

        internal:
            void displayInternal();
    };
}

#include "EndFormattingDecorations.hpp"

#endif //INTERNALEXAMPLE_TESTING_HPP
```

Next we need to define the implementation. This will go in `src/Testing.cpp`:

```c++
#include "Testing.hpp"

namespace internalexample
{
    using namespace simplex;

    //public
    Testing::Testing() {}

    void Testing::displayHelloWorld()
    {
        Console::WriteLine("Hello World!");
    }

    //internal
    void Testing::displayInternal()
    {
        Console::WriteLine("Only called interally");
    }
}
```

By default there is an `include/Example.hpp` and `src/Example.cpp` we will remove these. Next we will update the master header for our library. `InternalExample.hpp` in the project root folder will be changed to this:

```c++
#ifndef INTERNALEXAMPLE_HPP
#define INTERNALEXAMPLE_HPP

#include "include/Testing.hpp"

#endif //INTERNALEXAMPLE_HPP
```

We will also update `CMakeLists.txt` in the project root. Primarily we will be updating lines 18-21.

```cmake
#Add all the source files to build library
set(SourceFiles
    src/Testing.cpp
    )
```

The entire file will look like this for reference:

```cmake
cmake_minimum_required(VERSION 3.1.0)
project(InternalExample VERSION 2.8.0)

#Debian Packages required
# none
set (CMAKE_CXX_STANDARD 17)

set(ProjectType STATIC) #options are SHARED and STATIC

set(Packages

    )

set(SubProjects
  simplextk
    ) 

#Add all the source files to build library
set(SourceFiles
    src/Testing.cpp
    )

        #Tabbed over values do not need to be edited
        if(NOT TARGET ${PROJECT_NAME})
            add_library(${PROJECT_NAME} ${ProjectType} ${SourceFiles})
#target_link_libraries(${PROJECT_NAME} "-l_additional_libraries")
            # Unix systems required the dl library for dynamically loading libraries
            if (UNIX)
                target_link_libraries(${PROJECT_NAME} "-ldl")
            endif()

            if (CMAKE_CXX_COMPILER_ID STREQUAL "Clang" OR CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
                target_link_libraries(${PROJECT_NAME} "-lstdc++fs")
            endif()

            # Include files for this project
            include_directories("include")

            # Go through all the packages that are required. Find them, and add support.
            foreach(Package IN LISTS Packages)
                find_package(${Package} REQUIRED)
                include_directories(${${Package}_INCLUDE_DIRS})
                target_link_libraries(${PROJECT_NAME} ${${Package}_LIBRARIES})
            endforeach()

            # Add all subprojects. 
            foreach(Project IN LISTS SubProjects)
                # This is like an include guard on a header file, they can only be added once
                if(NOT TARGET ${Project})
                    add_subdirectory("../${Project}" ${Project})
                endif()
                include_directories("../${Project}")
                target_link_libraries(${PROJECT_NAME} ${Project})
            endforeach()

            if(EXISTS tests)
                include(CTest)
                enable_testing()
                #Add testing executables
                set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${FullOutputDir}/tests/${PROJECT_NAME}")
                add_subdirectory(tests)
                set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${FullOutputDir})
            endif()
        endif()

        #set(CPACK_PROJECT_NAME ${PROJECT_NAME})
        #set(CPACK_PROJECT_VERSION ${PROJECT_NAME})
        #include(CPack)
```

Lastly, we will update `main.cpp` in the main root of everything.

```c++
#include <simplextk.hpp>
#include <InternalExample.hpp>

int main ()
{
    internalexample::Testing testing{};
    testing.displayHelloWorld();

    return 0;
}
```

If you have cmake-tools installed in VSCode, at this point you can click the play button in the bottom toolbar.

![CMake Toolbar](images/CMakeToolbar.png)

And the output you should receive is:

```
Output:
Hello World
```

### How We Got Here/Why It Works

Before we can jump into the `internal` keyword, let's first look at why this hello program works. Starting in `main.cpp` it is including `simplextk.hpp` and `InternalExample.hpp`. `simplextk.hpp` is the library that explains everything the Simplex Toolkit is capable of doing, and `InternalExample.hpp` explains everything our library can do. This is the file we put `#include "include/Testing.hpp"` in.

We didn't edit it, but in the main root of everything there is a `CMakeLists.txt` file that states that we want to use the InternalExample library and the simplextk library.

Ok, so now we know why `main.cpp` is able to see the simplextk library and our InternalExample library. In `main.cpp` we can see that it creates an instance of our library and runs the `displayHelloWorld()` method.