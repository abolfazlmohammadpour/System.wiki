# What Is System

System Is A Namespace (Contains A Lot Of Class) Same As System In C# For C++

# How To Use

### In The First Step You Have To Clone The Repository In Directory Of Your Project By Following Command

`git clone https://github.com/abolfazlmohammadpour/System.git`

---

### The Next Step You Have To Linking `Include/System/System.hpp` File In `main.cpp` File Of Your Project Same As Following Example

```
Include
   └─ System
      ├─ Color.hpp
      ├─ Console.hpp
      ├─ Convert.hpp
      ├─ System.hpp
      └─  Type.hpp
Source
   └─ main.cpp
```

main.cpp

```cpp
#include "./../Include/System/System.hpp"

using namespace System;

Type::Integer main(Type::Integer argc, const Type::Character *argv[])
{
    return 0;
}
```

---

### You Can Now Use All Properties In The System Namespace

