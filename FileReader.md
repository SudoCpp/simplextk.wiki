# FileReader

### Purpose

`FileReader` is a derrived class of `StreamReader`. It implements all the required virtual methods that are needed to read a file.

### Instantiation

To instantiate `FileReader` you will need to pass in a string to the file path you would like to read from.

```c++
FileReader fileOnStack{"/path/to/file"};
FileReader* fileOnHeap = new FileReader{"/path/to/file"};
```

### Methods of Interaction

Like all `StreamReader` classes, there are multiple ways to interact with `FileReader`.

`bool read(string& str, unsigned int numberOfCharacters)`

The `read` method will read the number of characters specified and store the value into the string you pass by reference to it. If it is successful it will return true. This allows it to be placed into a for or while loop.

`string readLine()`

The `readLine` method will read an entire line of test to a \n character.

`void rewind(unsigned int numberOfCharacters)`

Want to read characters over again? `rewind` allows you to do this, it will go back the numberof characters you specify.

`void rewind()`

If you want to start at the beginning of the stream all over again, `rewind` will do that for you.