# SmartRef

For managing your pointers as references.

### Purpose

C++11 and onwards comes with a built in way to manage pointers with smart pointers. Smart pointers are able to use `*` and `->` to interact with the underlying pointer as if you were using the pointer itself. `SmartRef` takes a slightly different approach.

The premise that `SmartRef` works from is, we would put everything on the stack if we could but there are a couple reasons we don't.

 1. The Stack is only so big and we don't want it to overflow.
 2. We may not want to create an object right away, and if we have a reference we need to do that.

Although not prohibited, we are not operating on the premise that anyone would want a pointer to do pointer arithmetic. It may make code faster sometimes, it may be required in circumstances, but it can be hard to read 6 months later.

### How It Works

`SmartRef` is based on the principles of RAII. Essentially what you are doing is you are tying a pointer to an object on the stack. When the `SmartRef` container goes out of scope, the pointer will automatically be deleted for you.

Examples usually help clarify everything so let's look at a few.

Example of using in straight code.

```c++
//Not using SmartRefs
string* myString = new string{};

// ... perform a bunch of operations

//Required!!! Otherwise there will be a memory leak.
delete myString;

//Using SmartRefs
SmartRef<string> srMyString{new string{}};
string& myString = srMyString.getRef();

// ... perform a bunch of operations

//srMyString goes out of scope and automatically deletes the underlying pointer.
```

Example of using in a class.

```c++
class Example
{
    LargeObject* object;

    Example()
    : object{new LargeObject{}}
    { }
    ~Example()
    {
        //Make sure it is deleted so it doesn't leak
        delete object;
    }
    DoSomething()
    {
        object->perform();
    }
};

//With SmartRefs
class Example
{
    SmartRef<LargeObject> object;

    Example()
    : object{new LargeObject{}}
    { }
    DoSomething()
    {
        LargeObject& objRef = object.getRef();
        
        objRef.perform();
    }
};
```

In the second class you can see that object is created exactly the same way as before. However, the destructor does not have to be constantly maintained to make sure all pointers are getting deleted.

### Turning On and Off Management

Just like a pointer, you may not want to allocate a bunch of memory right away, until you need it. With `SmartRef` you can instantiate it with nothing. Later when you ready you can use `startManaging(new pointerType{});` to start managing that pointer. 

If you decide that you want the lifetime of the pointer to outlive the `SmartRef` or you want to free memory earlier than anticipated. You can use `stopManaging()` to get your pointer to do with it as you please.

```c++
SmartRef<LargeObject> objRef{new LargeObject{}};
LargeObject& object = objRef.getRef();

// Do things with object.

// I want to free the memory now because of a memory constraint.
LargeObject* objPtr = objRef.stopManaging();
delete objPtr;

// When objRef (SmartRef) goes out of scope it will NOT double delete.
```

### SmartRefArray

The `SmartRefArray` is a tool that you can use to manage multple pointers all in one object with the loss of some flexibility.

To use this, two requirements must be met.
 1. Your pointer type must be derived from simplex::object. (We need a base class to work off of.)
 2. You don't need to prematurely stop managing your pointer. (Once you start managing it you have to see it through to the end.)

 If these two requirements are satisfactory. Here is an example of how to use it.

 ```c++
 //Both LargeObject and BigObject are derived from simplex::object
 SmartRefArray sra{};
 LargeObject& largeObj = sra.add<LargeObject>(new LargeObject{});
 BigObject& bigObj = sra.add<BigObject>(new BigObject{});

 // Work with references in code

 // sra goes out of scope and the pointers behind largeObj and bigObj both are automatically deleted.
 ```