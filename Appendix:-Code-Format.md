# Code Format

With this project there is a very specific style. Knowing these guidlines will help you understand what the code is communicating to you without use of documentation.

PascalCase is refering to starting with an uppercase letter. camelCase is referring to starting with a lower case letter.

* namespaces - all lower case
* classes - Pascal Case
* methods (member functions) - Camel Case
* static methods (static member functions) - Pascal Case
* member variables - Camel Case
* static member variables - Pascal Case
* namespaces that act like a static class - Pascal Case

Essentially if you need `::` to reference it, it is Pascal Case. If you happen to see `::` and a lower case it is a nested namespace. If you see `.` that means to look for a camel case to reference it.

Seeing something passed by a pointer `*`, means that ownership is being transferred. So If you pass a pointer into a class, that class now is controling when that pointer will be destroyed. If an object is giving you a pointer, that means that you now own it and will need to delete it when you're done with it. If for some reason there is a class that excepts a pass by reference/value or pass by pointer, depending on how you send the parameter will determine if ownership is taken or not.

Lastly, you'll generally see classes initialized with `{}` rather than `()`. They means the same but they allow braces to always be used.

```c++
Class example1; //on stack
Class example2(); //not allowed incorrect initilization
Class example3{}; //on stack
Class* example4 = new Class(); //in free store
Class* example5 = new Class{}; //in free store
```