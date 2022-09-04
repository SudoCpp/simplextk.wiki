# Code Format

With this project there is a very specific style. Knowing these guidelines will help you understand what the code is communicating to you better without use of documentation, or at minimum while working with the library.

### Terminology

This documentation and the code will follow different terminology from the standard C++ terminology that you will see in books or online. "Member functions" will be referred to as "methods", "static member functions" therefore will be "static methods". If a function is free floating outside of a class it will still be referred to as a function. With variables this will be similar "member variables" will be called "class variables". Rather than referring to `void someMethod();` as it's definition it will be referred to as it's signature, unless it is explicitly being referred to in the header file as defining that the method exists using PIMPL. With these naming principles in mind you'll be able to understand all this documentation.

### Formatting Decorations

Originally when I started to work with UEFI code I saw decorations like IN, INOUT and OUT. I thought these were kind of stupid, but after eating some humble pie. I really do like that the method signature explains what is going on without having to find documentation. Therefore, a version of these is included as well.

* in - variable is going in only.
* inout - variable is going in (probably held in class instance), but may be changed.
* out - variable is an output and may be changed.
* nullalbe - variable is a pointer because the method needs `nullptr`.
* ownership - ownership is being passed. `in ownership` means method is taking ownership of your pointer. `out ownership` you are receiving ownership from the method of a pointer and are expected to delete it when finished. (More on ownership below.)
* slots - for a slot method to work, it has to match the parameters of it's corresponding signal. The `slots` decoration alerts you that these methods can't have their parameters changed without updating the corresponding signal.

### Naming Principles

UPPERCASE is all capital letters. lowercase is all lowercase letters. PascalCase is referring to starting with an uppercase letter for each word including the first word. camelCase is referring to starting with an uppercase letter for each word excluding the first word.

* namespaces - all lower case
* namespaces that act like a static class - Pascal Case
* classes - Pascal Case
* class variables (member variables) - Camel Case
* static class variables (static member variables) - Pascal Case
* methods (member functions) - Camel Case
* static methods (static member functions) - Pascal Case
* method variables - Camel Case

Essentially if you need `::` before it to reference it, it is Pascal Case. If you happen to see `::` and a lower case it is a nested namespace. If you see `.` that means to look for a camel case to reference it. The reason for this is to help avoid the "should I use `::` or `.`" issue as you're coding. Sometimes you know that you will want `::` that means you can begin to look for an uppercase first letter (generally, unless it is a nested namespace not acting like a class). The other somewhat common scenario is that it is easy to forget whether a method is static or not, now it's name will let you know.

### Ownership

The simplex toolkit is designed to manage some memory for you, however, just like you wouldn't want your house sitter to take your dog to the pound because it is noisy while they are staying at your house while you're on vacation, ownership needs to be made clear. Ownership is denoted by pointers and references. The next section will explain this principle in more detail.


### Calling Conventions

Seeing something passed by a pointer `*`, means that ownership is being transferred. So if you pass a pointer into a class's constructor, that class now is controlling when that pointer will be destroyed. If an object is giving you a pointer, that means that you now own it and will need to delete it when you're done with it. If a value is passed to you by reference that means that you do not own the memory location. Like having a company credit card, you are not able to go to the bank and claim ownership of the company and withdraw all the money and close the accounts. You don't own the money, you just have access to use it. Calling by `const` should be used if the value is read only and it should be passed by reference rather than value if it is something other than a number or it will be immediately be copied. Lastly, try to avoid passing back class instances by value (method 6) in examples below.

Examples:

```c++
void method1(SomeClass* instance); //You own this instance and are expected to delete it when you're done with it.
void method2(SomeClass& instance); //You are allowed to use this instance but the caller still owns it, also tells the caller you may change values of instance.
void method3(const SomeClass& instance); //You are allowed to use this instance but the caller still owns it, also tells the caller it will come back the way they sent it.

void method4(SomeClass instance); //Not preferred unless it would mean doing method4.
void method5(const SomeClass& instance)
{
    SomeClass myInstance{instance}; //If you're going to make a copy right away, just have c++ do that for you, use method3.
}
SomeClass method6() //Try to avoid if possible because the caller will not receive the original but rather a copy. If you have pointers in the class this can get messy very quickly since the original's destructor will be called.
{
    SomeClass originalInstance{};
    return originalInstance; //Creates a copy and sends back the copy
}
SomeClass& method7() //Never do this, you retain ownership, but there is no way to ever free the memory
{
    SomeClass* newMemory = new SomeClass{};
    return *newMemory;
}
```

### General Memory Information

A class itself should only be made up of variables that are either pointers or values. They should not contain any references in them. References mean that the class doesn't own the information and managing the lifetime of a reference and the lifetime of the class is a nightmare. Either create a copy or transfer ownership.

If a class has raw pointers as class variables, the destructor must be maintained to delete these variables. These destructor should also probably be virtual since they will break if they are inherited from and are not virtual. If the class has a pointer that it may or may not give up ownership of the destructor should delete it no matter what. When the ownership is transferred the class's pointer should be set to `nullptr`. Deleting a `nullptr` will not create a memory fault.

When working with methods generally the lifetime of the pointer must be managed immediately.

Examples:
```c++
void method1() // Do not do this
{
    int param1 = 10;
    double param2 = 20.0;
    SomeClass* pointer = new SomeClass{param1, param2};
    //...
    delete pointer;
}
void method2() //simplex::SmartRef way
{
    int param1 = 10;
    double param2 = 20.0;
    SmartRef<SomeClass> pointer = SmartRef<SomeClass>(param1, param2);
    SomeClass& reference = pointer.getRef();
    //...
}
void method3() //std smart pointers
{
    int param1 = 10;
    double param2 = 20.0;
    std::unique_ptr<SomeClass> pointer = std::make_unique<SomeClass>(param1, param2);
    //...
}
void method4()
{
    int param1 = 10;
    double param2 = 20.0;
    someClassPointer = new SomeClass{param1, param2}; //Ok as long someClassPointer is deleted in the destructor;
}
```

Any of the above are OK to use except for method1. Just creating a raw pointer and using it has some issues. One issue is that you need to remember to delete it whenever you're done with it. In the case of a `void` method, this is probably at the bottom of the method. If it returns a value, you need to remember to delete it before each return branch now, and going forward as you add code months later. Also, the simplex library makes use of `try`, `catch` and `throw`, if an exception is thrown and a raw pointer is present, there is no way to delete the pointer that was created because it is like calling a `return` to a specific spot with error information.

### Brace Usage

Lastly, you'll generally see classes initialized with `{}` rather than `()`. They mean the same thing but they allow braces to always be used.

```c++
Class example1; //on stack
Class example2(); //not allowed incorrect initialization
Class example3{}; //on stack
Class* example4 = new Class(); //in free store
Class* example5 = new Class{}; //in free store
```

In code if you run across `int someNumber;` this is generally not good because it was never initialized to anything. It is often preferred for it to say something like `int someNumber = 0;`. In the like manner, this code will shy away from having `ClassName instance;` and instead having `ClassName instance{};`; these two things mean the same thing, but the `{}` are being used to show that this memory is populated for lack of a better word.

### internal

This is a macro that is added and works much the same way as the `internal` keyword in C#. The method will have access from within the current project but external projects will not be able to use it. 