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

### Color.hpp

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

You Have To Write All Properties Of This Class To Console For Change Or Reset Color Of Console

### ResetColors : This Property Resets All Colors Of Console To Default

### BlackForeground : This Property Changes Foreground Color Of Console To Black
### BlackBackground : This Property Changes Background Color Of Console To Black

### RedForeground : This Property Changes Foreground Color Of Console To Red
### RedBackground : This Property Changes Background Color Of Console To Red

### GreenForeground : This Property Changes Foreground Color Of Console To Green
### GreenBackground : This Property Changes Background Color Of Console To Green

### YellowForeground : This Property Changes Foreground Color Of Console To Yellow
### YellowBackground : This Property Changes Background Color Of Console To Yellow

### BlueForeground : This Property Changes Foreground Color Of Console To Blue
### BlueBackground : This Property Changes Background Color Of Console To Blue

### PurpleForeground : This Property Changes Foreground Color Of Console To Purple
### PurpleBackground : This Property Changes Background Color Of Console To Purple

### CyanForeground : This Property Changes Foreground Color Of Console To Cyan
### CyanBackground : This Property Changes Background Color Of Console To Cyan

### WhiteForeground : This Property Changes Foreground Color Of Console To White
### WhiteBackground : This Property Changes Background Color Of Console To White

main.cpp
```c++
#include "./../Include/System/System.hpp"

using namespace System;

Type::Integer main(Type::Integer argc, const Type::Character *argv[])
{
    Console::Write(Color::BlackForeground);
    Console::WriteLine("Black");
    Console::Write(Color::ResetColors);

    Console::Write(Color::RedForeground);
    Console::WriteLine("Red");
    Console::Write(Color::ResetColors);

    Console::Write(Color::GreenForeground);
    Console::WriteLine("Green");
    Console::Write(Color::ResetColors);

    Console::Write(Color::YellowForeground);
    Console::WriteLine("Yellow");
    Console::Write(Color::ResetColors);

    Console::Write(Color::BlueForeground);
    Console::WriteLine("Blue");
    Console::Write(Color::ResetColors);

    Console::Write(Color::PurpleForeground);
    Console::WriteLine("Purple");
    Console::Write(Color::ResetColors);

    Console::Write(Color::CyanForeground);
    Console::WriteLine("Cyan");
    Console::Write(Color::ResetColors);

    Console::Write(Color::WhiteForeground);
    Console::WriteLine("White");
    Console::Write(Color::ResetColors);

    return 0;
}
```

Output

[Click Here To See Output Of Above Code](https://drive.google.com/file/d/1ELo7lAMtJwXbooGTIuwtH9uuM95EJOqP/view?usp=sharing)

main.cpp
```c++
#include "./../Include/System/System.hpp"

using namespace System;

Type::Integer main(Type::Integer argc, const Type::Character *argv[])
{
    Console::Write(Color::WhiteBackground);
    Console::Write(Color::BlackForeground);
    Console::Write("Black On White");
    Console::Write(Color::ResetColors);
    Console::WriteLine(Color::ResetColors);

    Console::Write(Color::CyanBackground);
    Console::Write(Color::RedForeground);
    Console::Write("Red On Cyan");
    Console::Write(Color::ResetColors);
    Console::WriteLine(Color::ResetColors);

    Console::Write(Color::PurpleBackground);
    Console::Write(Color::GreenForeground);
    Console::Write("Green On Purple");
    Console::Write(Color::ResetColors);
    Console::WriteLine(Color::ResetColors);

    Console::Write(Color::BlueBackground);
    Console::Write(Color::YellowForeground);
    Console::Write("Yellow On Blue");
    Console::Write(Color::ResetColors);
    Console::WriteLine(Color::ResetColors);

    Console::Write(Color::YellowBackground);
    Console::Write(Color::BlueForeground);
    Console::Write("Blue On Yellow");
    Console::Write(Color::ResetColors);
    Console::WriteLine(Color::ResetColors);

    Console::Write(Color::GreenBackground);
    Console::Write(Color::PurpleForeground);
    Console::Write("Purple On Green");
    Console::Write(Color::ResetColors);
    Console::WriteLine(Color::ResetColors);

    Console::Write(Color::RedBackground);
    Console::Write(Color::CyanForeground);
    Console::Write("Cyan On Red");
    Console::WriteLine(Color::ResetColors);

    Console::Write(Color::BlackBackground);
    Console::Write(Color::WhiteForeground);
    Console::Write("White On Black");
    Console::WriteLine(Color::ResetColors);

    return 0;
}
```

Output

[Click Here To See Output Of Above Code](https://drive.google.com/file/d/1lZQTbuB9JUslLwuHA7m4LJfYDT9oOBi2/view?usp=sharing)



