### Purpose for Ninja

Ninja itself doesn't actually do any compiling. Compiling is done by the compiler of your choice. It may be Clang, GCC, Microsoft's Visual C++ compiler, or another of your choosing.

If you have used Visual Studio you know that you can just right click on your solution and click build. This will automatically make sure that everything is built in the correct order and that all the files you want compiled are compiled the way you need them to. On Linux, historically, programmers have written MakeFiles which when used with `make` do the same thing. They make sure that only the files you want compiled are compiled, that the order is done in the correct order, and that any macros are defined to make sure everything happens correctly. Ninja is a build system like this. It accepts inputs and makes sure that things are done in the correct order and that macros are set correctly.

Ninja was designed to be fast. It will only has the compiler compile files that have changed and files that are dependent on those files. However, unlike MakeFiles or a solution (an xml file) in Visual Studio, ninja was not designed to have a programmer directly modify the inputs.

### Purpose of CMake

CMake is a tool to make compiling easier across multiple platforms.

As previously covered, Visual Studio has a solution (.sln) file which is actually an XML file. Visual Studio will modify this file as you add and remove files and folders. When you tell it to build, visual studio will figure out what order to build everything in and if something doesn't need to be recompiled it will exclude it. On Linux, `make` is a tool that does the same thing, except instead of using a .sln or .xml file. It uses a MakeFile, which is essentially a language that tells make what to do. What order to do things, where to save files when it is done compiling, etc...

CMake is yet another tool that has it's own "language". Using CMakeLists.txt you write out what is required to make sure your program is compiled correctly. You specify any libraries that are needed and what macros may need to be defined. Then CMake will automatically figure out what order to do everything in and you are able to output a .sln file for Visual Studio, or a MakeList file for `make` to use, and for the purpose of this brief "tutorial", it can also export everything ninja needs to build.

### Basics needed to use CMake

* CMake needs to be installed on your system. On Linux, you will probably find it in your OS repository.
* Ninja needs to be installed on your system. On Windows, you also need to make sure it is in your path. The easiest way I have found to do this, is to copy ninja.exe into the same folder where cmake.exe is installed. You can download this from www.ninja-build.org. On Linux, it should be in your OS repository.
* You need a compiler on your computer. Whether it be clang, gcc, msvc or another one. On Windows, tdm-gcc seems to be a good project to get you up and running compiling things on your computer.
* A text editor. I personally like Visual Studio Code with the cmake-tools extension from Microsoft.

On Debian/ubuntu/Linux Mint distributions of Linux this command will get you started:

Clang:
```bash
sudo apt install build-essential clang lldb cmake ninja-build
```

GCC:
```bash
sudo apt install build-essential g++ gcc gdb cmake ninja-build
```

### Required for CMakeLists.txt

You will need to create a directory (folder) somewhere on your computer that will hold all the code you want to compile. In that folder you will need to create a file called CMakeLists.txt.

Commands in this file are NOT case-sensitive.

To get started you will need these two lines:

```cmake
cmake_minimum_required(VERSION 3.0.0)
project(ProjectName VERSION 1.0.0)
```

I recommend using CMake version 3 and up. Your project name can be whatever you want to call it, without spaces. The version can be whatever version you want to use.

### Creating an executable file

Let's say you have a main.cpp file that says "Hello World". Your final CMakeLists.txt file would look like this:

```cmake
cmake_minimum_required(VERSION 3.0.0)
project(HelloWorld VERSION 1.0.0)

#Add all the source files to build executable
set(SourceFiles main.cpp)
add_executable(${PROJECT_NAME} ${SourceFiles})
```

Let's step through this quickly. You have are creating a variable called SourceFiles and that variable contains "main.cpp". If you wanted to have multiple files it is done this way: `set(VariableName FileA.cpp FileB.cpp FileC.cpp etc.cpp)` Then the add_executable needs to know what to call the output file, we are saying to use whatever the project is called from line 2. And the files to compile is the name of our variable in this case `SourceFiles`.

For sake of copy and paste friendliness. Create main.cpp in your folder and here is some hello world code.

```c++
#include <iostream>

int main()
{
    std::cout << "Hello World!" << std::endl;
}
```

Then we will make a `build` folder. So if you're using Visual Studio Code, you can use the console at the bottom or if you can open a Console/Terminal window on your machine.

Not on Windows
```bash
cd path/to/directory/not/needed/in/VSCode
mkdir build
cd build
cmake -G Ninja ..
ninja
```

On Windows
```dos
cd path\to\directory\not\needed\in\VSCode
mkdir build
cd build
cmake.exe -G Ninja ..
ninja.exe
```

The only difference between Windows and not Windows is that Windows requires the .exe on cmake and ninja. Future examples will exclude .exe and for Windows users will need to be added by hand.

So what is happening here? We have created a `build` directory and we go into that directory. Then we tell CMake that we want the output to be for Ninja (-G Ninja) and that we will find the CMakeLists.txt file in the parent directory (..). By doing it this way, all the output data is saved in the `build` directory rather than the root directory. Then the ninja line tells ninja to run.

If you update CMakeLists.txt you will need to run the cmake line again and then the ninja line again. If you DON'T update the CMakeLists.txt file you will not need to run the ninja line again but NOT the cmake line again.

After you have run these commands you will see in your build folder a program called HelloWorld (HelloWorld.exe). If you run this program from the command line you will see that it says "Hello World!". You can run this program from the console/terminal like this.

Not on Windows
```bash
cd path/to/directory/not/needed/in/VSCode
./HelloWorld
```

On Windows
```dos
cd path\to\directory\not\needed\in\VSCode
./HelloWorld.exe
```

### Creating a library

Let's say that you want to create a library rather than an executable file. There are two types of libraries you can created. A shared library which is a .dll on Windows and a .so on Linux (I think it's a .dylib on MacOS but I don't have anything Apple to check that against.) and a static library which is .lib on Windows and .a on Linux.

To make this easy we will do another example. Create in your root directory a file called `myLib.hpp` and one called `myLib.cpp`.

Now set your files to this:

myLib.hpp
```c++
#ifndef MYLIB_HPP
#define MYLIB_HPP

void show();

#endif //MYLIB_HPP
```

myLib.cpp
```c++
#include "myLib.hpp"
#include <iostream>

void show()
{
    std::cout << "Hello from library" << std::endl;
}
```

main.cpp
```c++
#include "myLib.hpp"

int main()
{
    show();
}
```

CMakeLists.txt
```cmake
cmake_minimum_required(VERSION 3.0.0)
project(HelloWorld VERSION 1.0.0)

#Add all the source files for myLib
set(LibSourceFiles myLib.cpp)

add_library(myLib SHARED ${LibSourceFiles})

#Add all the source files to build executable
set(SourceFiles main.cpp)
add_executable(${PROJECT_NAME} ${SourceFiles})
target_link_libraries(${PROJECT_NAME} myLib)
```

Console
```bash
cd build
cmake -G Ninja ..
ninja
```

Ok so let's look at all the files really quickly. `myLib.hpp` starts with header guards like every header needs. Then it states a that a function called `show()` will exist. `myLib.cpp` includes `myLib.hpp` and then it implements `show()` so that this function actually works. Next `main.cpp` includes `myLib.hpp`, so that it knows that there is a function called `show()` and inside `int main()` it calls the show function.

Next we look at `CMakeLists.txt` and we see that we have added `add_library`. We are giving it a name of myLib, stating that the library is a SHARED library (.dll/.so) specifying all the cpp files that make it work.

Farther down we see that we have added `target_link_libraries` and this is telling our executable that it will need `myLib` to work properly.

If you go into your `build` directory you will see that there is a program called `HelloWorld` and a library called `myLib.so` (`HelloWorld.exe` and `myLib.dll` on Windows). If you run HelloWorld again, now it will say "Hello from library".

So what is happening is (as with all Libraries) that `myLib.hpp` is telling our main function that a function called `show()` exists. None of the code for `show()` is in the `HelloWorld` program, instead it looks inside of `myLib.so` and runs the code from there.

Since this is a Shared library, all the code you add will make `myLib.so` larger and larger and `HelloWorld` will remain unaffected.

If you want to change to a Static library you just need to make these changes:

CMakeLists.txt
```cmake
cmake_minimum_required(VERSION 3.0.0)
project(HelloWorld VERSION 1.0.0)

#Add all the source files for myLib
set(LibSourceFiles myLib.cpp)

add_library(myLib STATIC ${LibSourceFiles})

#Add all the source files to build executable
set(SourceFiles main.cpp)
add_executable(${PROJECT_NAME} ${SourceFiles})
target_link_libraries(${PROJECT_NAME} myLib)
```

Console
```bash
cd build
cmake -G Ninja ..
ninja
```

As you can see only one line of code has changed. `SHARED` on the `add_library` line has been changed to `STATIC`. What this means is that in your build folder you will see that you have `HelloWorld` and you also have `myLib.a` (on Windows `HelloWorld.exe` and `myLib.lib`). And as with anything statically compiled, `HelloWorld` has all the data in it. This means that `myLib.a` does not need to be on the users computer, because everything is inside `HelloWorld`. Now, this can't always be done especially if the library has a licence of LGPL.

That is the basic workings of creating a library. Now let's look at adding 3rd Party Libraries.

### Using someone else's library

TODO