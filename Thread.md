# Thread

### Purpose

Multithreaded programming can get confusing unless you deal with threads all the time. Simplextk tries to make threading at least a little easier with its tools.

### Creating a new Thread

Threads are used to call a function or class method on another thread.

Here is an example of calling a free floating "global" function.

```c++
#include <simplextk.hpp>
using namespace simplex; //For condensed code

void printMessage(string msg)
{
    Console::WriteLine(msg);
}

int main()
{
    Thread<string> thread(&::printMessage, "Hello World!");
    thread.start();

    ThreadManager::WaitForAllThreadsToFinish(true);
    return 0;
}
```

In this first example, we have a function `printMessage` which takes a string and writes it to the Console. Inside the main function we create an instance of a thread. `Thread<string>` means the function we are calling will require a `string`. Next we have `&::printMessage`, `&` means that we are getting the address of this function. `::` doesn't have a class name before it which means it is global. `printMessage` is the name of the function itself. Then we pass in `Hello World!` as our parameter to pass in.

Unlike `std::thread`, simplex Threads have signals in them that you can connect to. To facilitate this, a thread will not start the second it is created and will have to explicitly call `start()`.

Behind the scenes there is a ThreadManager that adds several abilities to threading. One of these is to wait to make sure all threads have finished processing before letting the program end. If there is still a thread running and the program ends, may go into undefined behavior and crash. (This would not be good if it is supposed to be saving a file for instance.) The `true` parameter being passed to `WaitForAllThreadsToFinish` means that if some threads are waiting to be run (queued), don't run them, just let what is currently running finish.

Next let's look at an example with a class:

```c++
class TestClass
{
    public:
    void testFunc(string message)
    {
        Console::WriteLine(message);
    }
};

int main()
{
    TestClass testClass{};
    Thread<string> test(&TestClass::testFunc, testClass, "Hi!");
    test.start();

    ThreadManager::WaitForAllThreadsToFinish(true);
    return 0;
}
```

This is very similiar to above except that the 1st parameter is saying this comes from a class called `TestClass`, and the 2nd parameter is a reference to the instance of that class.

### Waiting

For normal threading you will have to either `join()` or `detach()` it. The equivilent to joining is to call `waitForFinsih()`. If you simply ignore the instance of `Thread` and it goes out of scope or it is deleted, it will automatically `detach()` for you.

### Signals

As aforementioned, signals are supported. The two signals are `started` and `finished`. Behind the scenes `ThreadManager` will start your threads for you. When you call `start` the thread may not start instantly. One example is if you turned on a maximum thread count. The `ThreadManager` will not exceed that maximum and will wait until another `Thread` has finished before starting your `Thread`.

```c++
    Thread<string> test(&TestClass::testFunc, testClass, "Hi!");
    test.started.connect<MySlotClass>(&MySlotClass::doOnStart, slotClassInstance);
    test.finished.connect<MySlotClass>(&MySlotClass::doOnFinish, slotClassInstance);
    test.start();
```

### Other Inforamtion

Threads also contain a variable called `isFinished`. This is set to true once the thread has finished doing it's task.

### ThreadManager

As mentioned previously, there is a `ThreadManager` behind the scenes. It's only available static methods are `WaitForAllTheadsToFinish` and `SetSettings`. We've touched on the `WaitForAllThreadsToFinish`, now let's look at settings.

The first setting is `multiThreadedProgram`. When this is true threads will be created and run as you would expect a thread to do. The interesting thing about this, is that if you set this to false, the program will effectively become a single threaded program. This may help with debugging because (as long as it is not a race condition) you will be stepping through the code knowing only this portion is running. Also, if the issue goes away, then it probably a race condition.

The second settings is `maximumNumberConcurrentThreads`. This will create something simliar to thread pool. If you set this variable to `0`, it will be unlimited for the number of threads. If you set it to any other number, it will only allow that many threads to run at a time and the threads will be queued with a first-in first-out order.

The third setting is `oneThreadPerClassInstance`. This feature may be helpful to prevent race conditions. Let's say you have a class called `Car` with two methods, `accelerate` and `stop`. Let's create two instances of this class one called `redCar` and one called `blueCar`. We want the `redCar` and the `blueCar` to be able to run in parallel using threads, but we don't want a car to `accelerate` and `stop` at the same time. If this setting is set to true. Only 1 thread for `redCar` will run at a time and only 1 thread for `blueCar` will run at a time. It is almost like the instance has it's own thread. (Example is below.)

The fourth setting is simliar to the last one and is called `globalFunctionsInOneInstance`. Sometimes global functions may work with global variables and you don't want them running all at the same time. This treats global functions as if they are an instance to a "global class". However, most people avoid global variables and global functions don't require limitations, then this can be set to false.

To set the settings it is pretty straight forward.

```c++
#include <simplextk.hpp>
using namespace simplex; //To keep things condensed in examples

class Car
{
    public:
    void accelerate;
    void stop;
};

int main()
{
    ThreadManagerSettings settings{};
    settings.multiThreadedProgram = true; //defaults to true
    settings.maximumNumberConcurrentThreads = 0; //defaults to 0
    //Showing example from above, setting this to true
    settings.oneThreadPerClassInstance = true; //defaults to false
    settings.globalFunctionsInOneInstance = false; //defaults to false

    ThreadManager::SetSettings(settings);

    Car redCar{};
    Thread<> redAccelerate(&Car::accelerate, redCar);
    Thread<> redStop(&Car::stop, redCar);
    Car blueCar{};
    Thread<> blueAccelerate(&Car::accelerate, blueCar);
    Thread<> blueStop(&Car::stop, blueCar);

    redAccelerate.start(); //Both will run at same time (different instances/cars)
    blueAccelerate.start();

    redAccelerate.waitForFinish();
    blueAccelerate.waitForFinish();

    blueStop.start(); //Both of these are for the blue car, blueAccelerate will not start until blueStop has completed.
    blueAccelerate.start();

    ThreadManager::WaitForAllThreadsToFinish(true);
    return 0;
}
```