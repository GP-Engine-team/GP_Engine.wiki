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

		MyScript_GENERATED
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

## Serialize a custom struct or class

It is very similar to serializing a script.
1. Reflect your class or your struct, and its data.
2. Add the Serialize() to what you want to serialize.

Example : 
```cpp
namespace GPG RFKNamespace()
{
	struct RFKStruct(Serialize()) MyCustomStruct
	{
		MyCustomStruct() = default;

		RFKField(Serialize())
		int i;

		MyCustomStruct_GENERATED
	};

	class RFKClass(Serialize()) MyCustomClass
	{
		MyCustomClass() = default;

		RFKField(Serialize())
		int i;

		MyCustomStruct_GENERATED
	};

	class RFKClass(Serialize()) MyScript : public GPE::BehaviourComponent
	{
		// Put your fields and methods here

		RFKField(Serialize()) 
		MyCustomStruct mySerializedCustomStruct;

		RFKField(Serialize()) 
		MyCustomClass mySerializedCustomClass;

		MyScript_GENERATED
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