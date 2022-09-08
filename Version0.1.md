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
    Console::Write("Hello");
    Console::Write("Bye");

    return 0;
}
```
Output
```
HelloBye
```

### WriteLine() : This Property Writes A String In Console And Moves The Cursor To New Line

main.cpp
```c++
#include "./../Include/System/System.hpp"

using namespace System;

Type::Integer main(Type::Integer argc, const Type::Character *argv[])
{
    Console::WriteLine("Hello");
    Console::WriteLine("Bye");

    return 0;
}
```

Output
```
Hello
Bye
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
Hello Bye
Hello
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
Hello Bye
Hello Bye
```
---

## Type

|      DataType     |   Equals To   |       DataType       |      Equals To     |         DataType        |        Equals To       |
|:-----------------:|:-------------:|:--------------------:|:------------------:|:-----------------------:|:----------------------:|
|      Boolean      |      bool     |     ShortInteger     |      short int     |       LongInteger       |        long int        |
|       Empty       |      void     |  SignedShortInteger  |  signed short int  |    SignedLongInteger    |     signed long int    |
|       String      |  std::string  | UnsignedShortInteger | unsigned short int |   UnsignedLongInteger   |    unsigned long int   |
|     Character     |      char     |        Integer       |         int        |     LongLongInteger     |      long long int     |
|  SignedCharacter  |  signed char  |       SignedInt      |     signed int     |  SignedLongLongInteger  |  signed long long int  |
| UnsignedCharacter | unsigned char |    UnsignedInteger   |    unsigned int    | UnsignedLongLongInteger | unsigned long long int |

|            DataType            |  Equals To  |
|:------------------------------:|:-----------:|
|      FloatingPointInteger      |    float    |
|   DoubleFloatingPointInteger   |    double   |
| LongDoubleFloatingPointInteger | long double |

---

## Convert

### ToLowerCase() : This Property Convert All Of Letters From The Input String To LowerCase And Return It

main.cpp
```c++
#include "./../Include/System/System.hpp"

using namespace System;

Type::Integer main(Type::Integer argc, const Type::Character *argv[])
{
    Console::WriteLine(Convert::ToLowerCase("HELLO"));
    Console::WriteLine(Convert::ToLowerCase("Bye"));

    return 0;
}
```

Output
```
hello
bye
```

### ToUpperCase() : This Property Converts All Of Letters From The Input String To UpperCase And Return It

main.cpp
```c++
#include "./../Include/System/System.hpp"

using namespace System;

Type::Integer main(Type::Integer argc, const Type::Character *argv[])
{
    Console::WriteLine(Convert::ToUpperCase("HELLO"));
    Console::WriteLine(Convert::ToUpperCase("Bye"));

    return 0;
}
```

Output
```
HELLO
BYE
```

### ToBoolean() : This Property Converts Number From The Input String To Boolean Value And Return It (0 : false , 1 : true)

main.cpp
```c++
#include "./../Include/System/System.hpp"

using namespace System;

Type::Integer main(Type::Integer argc, const Type::Character *argv[])
{
    Type::SignedInteger NumberOne = 0;
    Type::UnsignedInteger NumberTwo = 1383;

    std::cout << Convert::ToBoolean(NumberOne) << std::endl;
    std::cout << Convert::ToBoolean(NumberTwo) << std::endl;

    return 0;
}
```

Output
```
0
1
```

---

## Color 


