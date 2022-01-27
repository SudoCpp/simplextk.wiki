# object

### Purpose

The `object` class serves as a base class of basically everything. This allows there to be a common base class for everything so if you want to pass something completely generic you can do that. Also, this class provides a base so that the signal/slot mechanism can work.

### Inheriting From object

Inheriting from object is very easy. This example will not use the `using namespace` directive and fully qualify the names.

```c++
#include <simplextk.hpp> //include all simplex classes

namespace mynamespace
{
    class MyClass : public simplex::object
    {
        ...
    };
}
```