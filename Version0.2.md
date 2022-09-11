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

## Type

New Or Edited Version

|    Property   |                   Description                   |      Property     |                     Description                    |
|:-------------:|:-----------------------------------------------:|:-----------------:|:--------------------------------------------------:|
|  CharMinValue |     Minumum Numeric Value Of Character Type     |  ShortIntMinValue |     Minimum Numeric Value Of ShortInteger Type     |
|  CharMaxValue |     Maximum Numeric Value Of Character Type     |  ShortIntMaxValue |     Maximum Numeric Value Of ShortInteger Type     |
| SCharMinValue |  Minumum Numeric Value Of SignedCharactter Type | SShortIntMinValue |  Minimum Numeric Value Of SignedShortInteger Type  |
| SCharMaxValue |  Maximum Numeric Value Of SignedCharacter Type  | SShortIntMaxValue |  Maximum Numeric Value Of SignedShortInteger Type  |
| UCharMinValue | Minimum Numeric Value Of UnsignedCharacter Type | UShortIntMinValue | Minimum Numeric Value Of UnsignedShortInteger Type |
| UCharMaxValue | Maximum Numeric Value Of UnsignedCharacter Type | UShortIntMaxValue | Maximum Numeric Value Of UnsignedShortInteger Type |

|   Property   |                  Description                  |     Property     |                    Description                    |
|:------------:|:---------------------------------------------:|:----------------:|:-------------------------------------------------:|
|  IntMinValue |     Minumum Numeric Value Of Integer Type     |  LongIntMinValue |     Minimum Numeric Value Of LongInteger Type     |
|  IntMaxValue |     Maximum Numeric Value Of Integer Type     |  LongIntMaxValue |     Maximum Numeric Value Of LongInteger Type     |
| SIntMinValue |  Minumum Numeric Value Of SignedInteger Type  | SLongIntMinValue |  Minimum Numeric Value Of SignedLongInteger Type  |
| SIntMaxValue |  Maximum Numeric Value Of SignedInteger Type  | SLongIntMaxValue |  Maximum Numeric Value Of SignedLongInteger Type  |
| UIntMinValue | Minimum Numeric Value Of UnsignedInteger Type | ULongIntMinValue | Minimum Numeric Value Of UnsignedLongInteger Type |
| UIntMaxValue | Maximum Numeric Value Of UnsignedInteger Type | ULongIntMaxValue | Maximum Numeric Value Of UnsignedLongInteger Type |

|       Property       |                      Description                      |
|:--------------------:|:-----------------------------------------------------:|
|  LongLongIntMinValue |     Minumum Numeric Value Of LongLongInteger Type     |
|  LongLongIntMaxValue |     Maximum Numeric Value Of LongLongInteger Type     |
| SLongLongIntMinValue |  Minumum Numeric Value Of SignedLongLongInteger Type  |
| SLongLongIntMaxValue |  Maximum Numeric Value Of SignedLongLongInteger Type  |
| ULongLongIntMinValue | Minimum Numeric Value Of UnsignedLongLongInteger Type |
| ULongLongIntMaxValue | Maximum Numeric Value Of UnsignedLongLongInteger Type |

---

## Convert

New Or Edited Properties

### ToBoolean() : This Property Converts Any DataType To Boolean DataType And Return It (0 Is Equal To false And 1 Is Equal To True)

main.cpp
```c++
#include "./../Include/System/System.hpp"

using namespace System;

Type::Integer main(Type::Integer argc, const Type::Character *argv[])
{
    Type::Boolean True = true;
    Type::Boolean False = false;
    Type::Integer IntegerTrue = 10;
    Type::Integer IntegerFalse = 0;

    Console::WriteLine(Convert::ToBoolean(True));
    Console::WriteLine(Convert::ToBoolean(False));
    Console::WriteLine(Convert::ToBoolean(IntegerTrue));
    Console::WriteLine(Convert::ToBoolean(IntegerFalse));

    return 0;
}
```

Output
```
1
0
1
0
```

### ToString() : This Property Converts Any DataType To String DataType And Return It

main.cpp
```c++
#include "./../Include/System/System.hpp"

using namespace System;

Type::Integer main(Type::Integer argc, const Type::Character *argv[])
{
    Type::Integer Integer = 1383;

    Console::WriteLine(Convert::ToString(Integer));

    return 0;
}
```

Output
```
1383
```

### StringReverse() : This Property Reverses A String And Return It

main.cpp
```c++
#include "./../Include/System/System.hpp"

using namespace System;

Type::Integer main(Type::Integer argc, const Type::Character *argv[])
{
    Type::String String = "String";

    Console::WriteLine(String);
    Console::WriteLine(Convert::StringReverse(String));

    return 0;
}
```

Output
```
String
gnirtS
```



