# StreamReader (Pure abstract class)

### Purpose

The StreamReader class is designed to serve as a base class for streams that read information. A couple of it's derrived classes are FileReader for ease of reading files and StringReader for reading strings.

### Methods

All derrived classes must have the following methods.

`bool read(string& str, unsigned int numberOfCharacters)`

The `read` method will read the number of characters specified and store the value into the string you pass by reference to it. If it is successful it will return true. This allows it to be placed into a for or while loop.

`string readLine()`

The `readLine` method will read an entire line of test to a \n character.

`void rewind(unsigned int numberOfCharacters)`

Want to read characters over again? `rewind` allows you to do this, it will go back the numberof characters you specify.

`void rewind()`

If you want to start at the beginning of the stream all over again, `rewind` will do that for you.