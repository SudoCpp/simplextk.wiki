### Purpose

The Console static class is a means to get information to and from the console. For C++ programmers this is aimed and replacing `std::cout` and `std::cin`.

### Writing to the Console

For the console you can either write to the standard output or to the error output. The Console class supports writing to both of these in two ways.

```c++
Console::Write("Message to standard output\n");
Console::WriteLine("No new line character needed");
Console::WriteError("Error message\n");
Console::WriteErrorLine("New error with no new line needed");
```

Ouput
```
Message to standard output.
No new line character needed.
Error message
New error with no new line needed
```

### Getting inputs from the console

There are 3 ways to get inputs from the console.
1. Prompt
2. Reading input with number of characters specified
3. Reading to the end of a line

Using `Console::Prompt` is a combination between using `Console::WriteLine` and `Console::ReadLine`. It will pose a question and then expect a response back. `Console::ReadLine` will wait until the user presses enter. `Console::Read` will just read in the number of characters specified ahead of time.

```c++
string mood = Console::Prompt("How are we feeling today? ");
Console::WriteLine("User is feeling: " + mood);
```
```
How are we feeling today? Happy
User is feeling: Happy
```