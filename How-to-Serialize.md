# How to Serialize in GP Engine

## Serialize a script

1. Reflect the class and add the Serialize() property to it.
2. Reflect your field and add the Serialize() property to it.

Example : 
```cpp
// MyScript.hpp

// Put your includes here
#include "Engine/ECS/Component/BehaviourComponent.hpp"

// Generated
#include "Generated/MyScript.rfk.h"

namespace GPG RFKNamespace()
{
	class RFKClass(Serialize()) MyScript : public GPE::BehaviourComponent
	{
		// Put your fields and methods here

		RFKField(Serialize()) 
		float mySerializedFloat;

		RFKField(Serialize()) 
		GPM::Vec3 mySerializedVector;

		RFKField(Serialize()) 
		GameObject* mySerializedPointer;

		RFKField(Serialize()) 
		GPE::Function* mySerializedFunctionPtr;

		MyScript_GENERATED()
	};
}

```
```cpp
// MyScript.cpp

// Put your includes here
#include "MyScript.hpp"

// Generated
#include "Generated/MyScript.rfk.h"
File_GENERATED

// Put your code here

```
