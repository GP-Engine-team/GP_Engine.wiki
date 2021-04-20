How to create a new Component ?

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
} // namespace )

```

MyFpsScript.cpp :
```cpp
#include "myFpsScript.hpp"

#include "Generated/myFpsScript.rfk.h"
File_GENERATED

// Functions declaration
// ...
```