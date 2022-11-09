# Hello World Example

## Purpose

This is to show how to quickly get started with the simplextk. And how to interact with the file structure so that you can begin to write libraries and executables with it.

## Tutorial

### Creating A New Project

First we will pull down the simplextk-QuickStart repository to get a bash script. On Linux or Mac just open a terminal window. In Windows, load up git-bash.

```bash
git clone https://github.com/SudoCpp/simplextk-QuickStart.git
```

Next we will go into the folder it created and run the script.

```bash
cd simplextk-QuickStart
./SimplexQuickStart.sh
```

The script will ask you various questions such as the name of your project and whether you want it statically compiled or not.

It will create a folder for you with the name of your project inside the simplextk-QuickStart folder and you can move your newly created workspace folder to any location you would like. I will create one called "ExampleProject" so you can follow along if you would like.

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
ExampleProject
Do you want your project to be compiled statically? (Y/n) 
Y
Do you want initialize a git repository? (Y/n)
Y

... Automatic Script Running

Would you like to add another project? (y/N)
N

... Script finalizing your project...
```

### Running The New Project

On my setup I will be using Visual Studio Code with the C++ extensions added. (Including CMake-Tools).

When I open the workspace folder it looks like this:

![Example Project Tree](images/ExampleProjectTree.png)

At this point, you should just need to click the play button on the bottom tool bar to see the result.

![CMake-Tools bar](images/CMakeToolbar.png)

If you don't see this option, make sure CMake-Tools is installed. Then press `F1` and type "CMake", you should see "CMake:Configure" running this should fix that issue.

Once you run it you sould see "Hello World!" in your terminal output in Visual Studio Code.

### How Does It Work? / Breaking It Down

Now that you've run the program you will see that the `bin` folder is populated. It will have the name of your operating system and it's bitness (32-bit/64-bit) and it will have a debug folder. In this debug folder you will see all the things that have been built. There will be a shared library, on Linux `libsimpletk.so`, on Window if you used GCC `libsimplextk.dll` and if you used MSVC `simplextk.dll`. There will be the main program `Main` (`Main.exe` on Windows). There is also a static libs folder, which is where you will find `libExampleProject.a` (`libExampleProject.lib` on Windows).

So we already have a small feat here. We are using both static and dynamic libraries with our program. If you've tried to do this by hand in the command line, you will know that CMake is doing quite a bit of heavy lifting for us.

First let's look at how does all think linking to libraries occur. In the workspace folder you will see a file called `CMakeLists.txt`, on lines 31-34 you will see:

```
set(SubProjects
    simplextk
    ExampleProject
    )
```

These are the lines that say that we want `main.cpp` to be able to use the simplextk library and our ExampleProject library.

In `main.cpp` you will see on line 11, it is creating an instance of a class called "Example". This `Example` class is crated by default to get you started and is found in "ExampleProject/include/Example.hpp". You will notice however, that `main.cpp` no where says to include this header file. So where does it find this information? It is included in line 2, `#include <ExampleProject.hpp>`.

Let's go into the ExampleProject's root and open up the file called `ExampleProject.hpp`.

This is a very short file for now. There is only one entry, `#include "include/Example.hpp"`. As you make header files you will need to add their includes in here so that external projects can just include this master header file rather than having to know the names of all the classes and hpp files.

Next let's head over to include/Example.hpp and see how it is written. It has the standard include guards for a header file and then it has `#include <simplextk.hpp>`. You'll notice that `<>` are used when referring to another library since it is "external" to this library, then on the next line you will see `#include "FormattingDecorations.hpp"`, which uses `""`. The first include gives us access to everything the simplextk library has to offer. The second include gives us some formatting options and keywords. For instance you will see the keyword `in` being uses, this is a decoration so that the caller knows that this is an input to the method. `internal` is another keyword, this is basically the same as `public` for anything in the same library, but it can't be accessed outside the library.

Quick aside on `internal`. The constructor of this class calls that internal method to display the text and it works. However, in `main.cpp` from before, line 12 is commented out. If you try to call the internal method `displayText` from outside the library, the compiler will error saying that it is private in it's context.

Ok up to this point we have seen how `main.cpp` uses CMake to link to libraries. We've seen how `main.cpp` can include one combined header for the whole library to see what is available. We've see a few methods declared. Next, let's head over to the `src` folder to see how `Example.cpp` is implemented.

This file is pretty run of the mill. Nothing too terribly unusual here except on line 3 we are #defining a macro called `__class__` and we #undef it on line 20. This macro is used for the `simplex::Exception` class and is not needed at this moment.

To conclude this introduction we will go to the `CMakeLists.txt` in the project ExampleProject root. There are a few things in here. Line 8 shows how to switch between this library being static (`.a` or `.lib`) and dynamic (`.so` or `.dll`). Lines 14-16 show that we need to also include the simplextk library to make this library work. Lines 19-21 show which `.cpp` files need to be included to build this library.

### Wrapping It Up

This concludes the Hello World tutorial and explaination. The biggest take away for when you begin to develop is this. Whenever you create a header `.hpp` file remember to add it to the project's main `.hpp` file (`ExampleProject.hpp` in this case). And whenever, you add a `.cpp` file remember to add it to the project's `CMakeLists.txt`. If you remember to add it in these two locations, you should be able to use the library without any issues.

Enjoy!