# Pointer to Implementation or PIMPL

PIMPL is a programming strategy to make programs compile faster and to hide details of how things work so that people can just use them.

For a real world analogy, let's look at a laptop for an example. It quite literally is a black box, when it is closed. It has a few USB ports on it, may have an HDMI port and it may have a headphone jack.

This looking at the outward appearance is bit like a header file.

```c++
class Laptop
{
    public:
    Port USB1;
    Port USB2;
    Button Power;
    Port HeadphoneJack;
    Port HDMI;

    void PushPowerButton();
};
```

From this point forward we can include this header file in our code and we know what we can do. We can see from the outside what is available to us. This is often referred to as an "interface", but it is how we interface with our code. You will notice that the implementation is not visible. What happens when you call "PushPowerButton()"? At this point, we don't care, we just know it is something we can do. 

Now for a program to work we do have to define the implementation. So in a seperate .cpp file we will do this.

```c++
#include "Laptop.hpp"

void Laptop::PushPowerButton()
{
    ...
}
```

If this is new to you, you'll notice that `Laptop::` is in front of our method name. That is because we have already declare it existed, now we saying what it means.

As we write code we will only `#include` .hpp files, we will never `#include` .cpp files. We only care how we interact with our objects, the implementation "will take care of itself". It is like ordering delivery, food appears at the door, we don't care what type of vehicle brought it there or how much fuel was in their fuel tank.

All that being said, for a program to work, the implementation has to be known at some point. At that point is when we compile. When we write our compiler command out it might look like this:

`g++ main.cpp Laptop.cpp`

Let's say our main.cpp looks like this:

```c++
#include "Laptop.hpp"

int main()
{
    Laptop laptop;
    laptop.PushPowerButton();
    return 0;
}
```

So our main.cpp knows that a Laptop class exists, and within that class it can push a power button. The compiler will see that, yes this is possible and that will turn into main.o an object file (.obj on Windows). Next it will compile Laptop.cpp, and it will see how the definition is implemented and make a Laptop.o file. Lastly, the linker will take all the object files and link them together. If we call PushPowerButton, it will look at all the object files and make sure that someone somewhere has implemented that and that it can actually be called. At this point, if there are any functions or methods that are created but never ever called, it may just throw them away to make the final executable file as small as possible. 

This is the basics of PIMPL.