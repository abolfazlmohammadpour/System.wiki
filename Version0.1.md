# Version0.1

# Project Tree

```
Include
   └─ System
      ├─ Color.hpp
      ├─ Console.hpp
      ├─ Convert.hpp
      ├─ System.hpp
      └─ Type.hpp
Source
   └─ main.cpp
```

### Color.hpp : 

This File Contains A Class With Color Name In System Namespace. Inside Of Color Class There Are Many Properties For Change Color Of Console.

### Console.hpp

This File Contains A Class With Console Name In System NameSpace. Inside Of Cosnole Class There Are Many Properties For Work With Console.

### Convert.hpp

This File Contains A Class With Convert Name In System Namespace. Inside Of Convert Class There Are Many Properties For Conver A Datatype To Another Datatype.

### System.hpp

Inside Of This File There Are All Files Of This Project And All Header Files To We Need In This Project.

### Type.hpp

This File Contains A Class With Type Name In System Namespace. Inside Of This Class There Are Many Custom Type To They Are Like All Datatype In C++ Programming Language.

---

## Console

### Write() : This Property Writes A String In Console

main.cpp
```c++
#include "./../Include/System/System.hpp"

using namespace System;

Type::Integer main(Type::Integer argc, const Type::Character *argv[])
{
    Console::Write("ABOLFAZL");
    Console::Write("MOHAMMADPOUR");

    return 0;
}
```
Output
```
ABOLFAZLMOHAMMADPOUR
```

### WriteLine() : This Property Writes A String In Console And Moves The Cursor To New Line

main.cpp
```c++
#include "./../Include/System/System.hpp"

using namespace System;

Type::Integer main(Type::Integer argc, const Type::Character *argv[])
{
    Console::WriteLine("ABOLFAZL");
    Console::WriteLine("MOHAMMADPOUR");

    return 0;
}
```

Output
```
ABOLFAZL
MOHAMMADPOUR
```

### Read() : This Property Reads A String Without Space From Console And Return It

main.cpp
```c++
#include "./../Include/System/System.hpp"

using namespace System;

Type::Integer main(Type::Integer argc, const Type::Character *argv[])
{
    Type::String FullName = "";

    FullName = Console::Read();

    Console::WriteLine(FullName);

    return 0;
}
```

Output
```
ABOLFAZL MOHAMMADPOUR
ABOLFAZL
```

### ReadLine() : This Property Reads A Line From Console And Return It

main.cpp
```c++
#include "./../Include/System/System.hpp"

using namespace System;

Type::Integer main(Type::Integer argc, const Type::Character *argv[])
{
    Type::String FullName = "";

    FullName = Console::ReadLine();

    Console::WriteLine(FullName);

    return 0;
}
```

Output
```
ABOLFAZL MOHAMMADPOUR
ABOLFAZL MOHAMMADPOUR
```