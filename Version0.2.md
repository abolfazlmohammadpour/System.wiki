# Version0.2

# Project Tree

```
Include
   └─ System
      ├─ Array.hpp
      ├─ Color.hpp
      ├─ Console.hpp
      ├─ Convert.hpp
      ├─ System.hpp
      └─ Type.hpp
Source
   └─ main.cpp
```

### Array.hpp

This Files Contains A Class With Array Name In System Namespace. Inside Of This Class There Are Many Properties For Work With Array.

--- 

## Array

### CreateArray() : This Property Creates An Array With Custom Type, Lenght And Values And Return Address Of First Member Of Array. First Argument Of This Property Is For Length Of Array And Next Arguments Are For Values Of Array.

### RemoveArray() : This Property Removes The Array To Created By `CreateArray()`

### ExecutableOutput() : This Property Creates An Executable Output Of Any Array And Return Executable Output. First Argument Of This Property Is For Length Of The Array And Second Argument Is The Array

main.cpp
```c++
#include "./../Include/System/System.hpp"

using namespace System;

Type::Integer main(Type::Integer argc, const Type::Character *argv[])
{
    Type::Integer *Numbers = Array::CreateArray<Type::Integer>(5, 10, 20, 30, 40, 50);

    Console::WriteLine(Array::ExecutableOutput(5, Numbers));

    Array::RemoveArray(Numbers);

    return 0;
}
```

Output
```
{10, 20, 30, 40, 50}
```

---

## Console

New Or Edited Properties 

### Write() : This Property Writes Any DataType In Console

main.cpp
```c++
#include "./../Include/System/System.hpp"

using namespace System;

Type::Integer main(Type::Integer argc, const Type::Character *argv[])
{
    Console::Write("I Was Born In : ");
    Console::Write(2004);

    return 0;
}
```

Output
```
I Was Born In : 2004
```

### WriteLine() : This Property Write Any DataType In Console And Move Cursor To New Line

main.cpp
```c++
#include "./../Include/System/System.hpp"

using namespace System;

Type::Integer main(Type::Integer argc, const Type::Character *argv[])
{
    Type::Integer Integer = 0;
    Type::String String = "String";

    Console::WriteLine(Integer);
    Console::WriteLine(String);

    return 0;
}
```

Output
```
0
String
```

---

