# Singleton
### Purpose

Some people like singleton's and some people don't and this isn't the place to say if they are a good thing or not. However, there is one problem that you can run into with singleton's. They usually don't call their destructor. Now normally, this probably isn't a huge issue because any pointers that are allocated will be free'd by the OS when the program is winding down. 

I personally ran into an issue when I was using a singleton for something it probably wasn't designed for. I was playing with ncurses which tweaks the terminal when it starts up so that it can work properly. However, when the program ended, the terminal settings were never reset so the terminal was basically broken for normal use. This class will make sure all your singletons call their destructors. The only caveat is that your class needs to inherit from `simplex::Singleton`, which will add a small amount of overhead.

### How to use

Well, the easiest way to show this is just an example:

```c++
#include <Singleton.hpp>
using namespace simplex; //For condensed code

class MySingleton : public Singleton // need to inherit from this class
{
    //Private
    static MySingleton* instance;
    MySingleton() : Singleton(this) //Needed to "register" this class to be deleted
    {
    }
    Public:
    static MySingleton* getInstance()
    {
        if(instance == nullptr)
            instance = new MySingleton{};
        return instance;
    }
    virtual ~MySingleton()
    {
        //Do things that need to be run when singleton is unwinding
    }
};

MySingleton::instance = nullptr; //Reserve a spot in memory

int main()
{
    MySingleton* grabInstance = MySingleton::getInstance();
    return 0; //MySingleton will call destructor
} 
```