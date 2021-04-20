How to create a new Component ?

1. Create your file
2. Reflect the file (include .rfk.h in the .hpp and add File_GENERATED in the .cpp)
3. Create your Component class
4. Reflect your Component class (add RFKClass() and MyClass_GENERATED) 
5. Reflect the namespace the class is in if necessary
6. Don't forget to add the ComponentGen property to RFKClass() or random crashes can happen /!\
7. You can add the property Inspect() if you want the class to be inspected
8. You can add the property Serialize() if you want the class to be saved and loaded

The default constructor and destructor must not be deleted.
Components can't be moved, since they have to be fixed in memory.

MyFpsScript.hpp :
```cpp
// includes
// ...

// Generated
#include "Generated/myFpsScript.rfk.h"

namespace GPG RFKNamespace()
{
    class RFKClass(Inspect(), ComponentGen, Serialize()) MyFpsScript : public GPE::BehaviourComponent
    {
    public:
        inline MyFpsScript(GPE::GameObject & owner) noexcept
            : GPE::BehaviourComponent(owner)
        {

        }

        MyFpsScript() noexcept                         = default;
        MyFpsScript(const MyFpsScript& other) noexcept = delete;
        MyFpsScript(MyFpsScript && other) noexcept     = delete;
        virtual ~MyFpsScript() noexcept                = default;

        MyFpsScript& operator=(MyFpsScript const& other) noexcept = delete;
        MyFpsScript& operator=(MyFpsScript&& other) noexcept = delete;

        MyFpsScript_GENERATED
    };
} 

```

MyFpsScript.cpp :
```cpp
#include "myFpsScript.hpp"

#include "Generated/myFpsScript.rfk.h"
File_GENERATED

// Functions declaration
// ...
```