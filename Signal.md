# Signal

### Purpose / What are Signals and Slots

I believe that the Qt framework was the first to invent the concept of signals and slots. Besides both "signal" and "slot" starting with the letter "s", what does this mean? Well, if you've worked with other languages you might know them as events. In the simplest form, the way it works is you have a signal you can attach functions to it from other objects. When you "emit" the signal, all of those functions (slots) will be automatically called for you. So for example, let's say when you click a button on an application, you want to call a function that makes the button look pressed down and pop back up, and you also want that button to actually do something. This is an example of two possible function attached to that one signal.

### Requirements

For any class you want to use signals and slots you will need to inherit from either `simplex::object` or `simplex::SupportsSignals`. To inherit from object you will need `#include <object.hpp>`. The benefit of inheriting from `simplex::object` is that you can pass your objects around to generic methods that are looking for a `simplex::object` type. Otherwise, you do `#include<SupportsSignals.hpp>`. Either way, this will add some boilerplate code behind the scenes to make sure that when objects go out of scope that they don't try to call non-existent instances.

### Example

```c++
#include <object.hpp>
#include <Console.hpp>
#include <string.hpp>
using namespace simplex; //For condense example code

class MySignallingClass : public object
{
    public:
    Signal<int, double> twoVarSignal;
    Signal<> emptySignal;
};

class MySlotClass : public object
{
    string slotName;

    MySlotClass(string slotName) : slotName{slotName} {}
    
    void print()
    {
        Console::WriteLine("From slot '"+slotName+"' Printing....");
    }

    void print(int value1, double value2)
    {
        Console::WriteLine("From slot '"+slotName+"' Value 1: "+string::FromNumber(value1)+" Value2: "+string::FromNumber(value2));
    }
};

int main()
{
    MySignallingClass sigInstance{};
    MySlotClass slot1{"slot1"};
    MySlotClass slot2{"slot2"};

    sigInstance.twoVarSignal.connect<MySlotClass>(&MySlotClass::print, slot1);
    sigInstance.twoVarSignal.connect<MySlotClass>(&MySlotClass::print, slot2);
    sigInstance.emptySignal.connect<MySlotClass>(&MySlotClass::print, slot1);
    sigInstance.emptySignal.connect<MySlotClass>(&MySlotClass::print, slot2);

    sigInstance.twoVarSignal.emit(5, 2.3); // Will call print(int, double) on both linked slot classes
    sigInstance.emptySignal.emit(); // Will call print() on both linked slot classes
}
```

Output
```
From slot 'slot1' Value 1: 5 Value 2: 2.3
From slot 'slot2' Value 1: 5 Value 2: 2.3
From slot 'slot1' Printing....
From slot 'slot2' Printing....
```

### Order of Slot Calling

Slots do not nessarily fire in the order that they were added. Behind the scenes the connections are stored in a std::unordered_map, and it stores data according to a hash. For our purposes, the order is "random" because it is unordered. However, we can be sure that each `slot` will be called but do not try to rely on a specific order.