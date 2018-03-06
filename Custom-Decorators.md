To improve translation and compatibility to different Lua interfaces, the TypscriptToLua transpiler supports several custom decorators that slightly change translation results. This page documents the different decorators supported.

#### Table of Contents
* [CompileMembersOnly](#compilemembersonly)
* [PureAbstract](#pureabstract)
* [Extension](#extension)
* [Phantom](#phantom)
* [TupleReturn](#tuplereturn)

## CompileMembersOnly
**Target elements:** `(declare) enum`

This decorator removes an enumeration's name after compilation and only leaves its members. Primarily used for APIs with implicit enumerations.

**Example**
```typescript
/** !CompileMembersOnly */
enum myEnum {
    myEnum_memberA,
    myEnum_memberB,
    myEnum_memberC = "c"
}
```
Translates to:
```lua
myEnum_memberA = 0
myEnum_memberB = 1
myEnum_memberC = "c"
```

## PureAbstract
**Target elements:** `declare class`

This decorator marks a class declaration as purely abstract. The result is that any class extending the purely abstract class will not extend this class in the resulting Lua.

**Example**
```typescript
/** !PureAbstract */
declare class myAbstractClass {
}
class myClass extends myAbstractClass {
}
```
Translates to:
```lua
myClass = {}
myClass.__index = myClass
function myClass.new(...
```

## Extension
**Target elements:** `class`

The Extension decorator marks a class as an extension of an already existing class. This causes the class header to not be translated, preventing an override of the existing class.

**Example**
```typescript
/** !Extension */
class myBaseClass{
    myFunction(): void {}
}
```
Translates to:
```lua
function myBaseClass.myFunction(self) end
```

## Phantom
**Target elements:** `namespace`

This decorator marks a namespace as a phantom namespace. This means all members of the namespace will be translated as if they were not in that namespace. Primarily used to prevent scoping issues.

**Example**
```typescript
/** !Phantom */
namespace myNameSpace {
    function myFunction(): void {}
}
```
Translates to:
```lua
function myFunction() end
```

## TupleReturn
**Target elements:** `(declare) function`

This decorator indicates a function returns a lua tuple instead of a table. It influences both destructing assignments of calls of that function, as well as changing the format of returns inside the function body.

**Example**
```typescript
/** !TupleReturn */
function myFunction(): [number, string] {
    return [3, "4"];
}
let [a,b] = myFunction();
```
Translates to:
```lua
function myFunction()
    return 3, "4"
end
local a, b = myFunction()
```