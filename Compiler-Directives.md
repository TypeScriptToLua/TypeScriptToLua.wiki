To improve translation and compatibility to different Lua interfaces, the TypscriptToLua transpiler supports several custom directives that slightly change translation results. This page documents the different decorators supported. The syntax of the compiler directives use the JSDoc syntax.

#### Table of Contents
* [compileMembersOnly](#compilemembersonly)
* [pureAbstract](#pureabstract)
* [extension](#extension)
* [phantom](#phantom)
* [tupleReturn](#tuplereturn)

## compileMembersOnly
**Target elements:** `(declare) enum`

This decorator removes an enumeration's name after compilation and only leaves its members. Primarily used for APIs with implicit enumerations.

**Example**
```typescript
enum myEnum {                                 myEnum = {}
    myEnum_memberA,         Translates to     myEnum.myEnum_memberA = 0
    myEnum_memberB,         ============>     myEnum.myEnum_memberB = 1
    myEnum_memberC = "c"                      myEnum.myEnum_memberC = "c" 
}
```
```typescript
/** @compileMembersOnly */
enum myEnum {
    myEnum_memberA,         Translates to     myEnum_memberA = 0
    myEnum_memberB,         ============>     myEnum_memberB = 1
    myEnum_memberC = "c"                      myEnum_memberC = "c" 
}
```

## pureAbstract
**Target elements:** `declare class`

This decorator marks a class declaration as purely abstract. The result is that any class extending the purely abstract class will not extend this class in the resulting Lua.

**Example**
```typescript
declare class myAbstractClass {                         myClass = myClass or myAbstractClass.new()
}                                       Translates to   myClass.__index = myClass
class myClass extends myAbstractClass { ============>   myClass.__base = myAbstractClass
}                                                       function myClass.new(...
```
```typescript
/** @pureAbstract */
declare class myAbstractClass {         Translates to   myClass = myClass or {}
}                                       ============>   myClass.__index = myClass
class myClass extends myAbstractClass {                 function myClass.new(...
}
```

## extension
**Target elements:** `class`

The Extension decorator marks a class as an extension of an already existing class. This causes the class header to not be translated, preventing an override of the existing class.

**Example**
```typescript
class myBaseClass{                            myBaseClass = myBaseClass or {}
    myFunction(): void {}     Translates to   myBaseClass.__index = myBaseClass
}                             ============>   ...
                                              function myBaseClass.myFunction(self) end
```
```typescript
/** @extension */
class myBaseClass{            Translates to
    myFunction(): void {}     ============>   function myBaseClass.myFunction(self) end
}
```

## phantom
**Target elements:** `namespace`

This decorator marks a namespace as a phantom namespace. This means all members of the namespace will be translated as if they were not in that namespace. Primarily used to prevent scoping issues.

**Example**
```typescript
namespace myNameSpace {             Translates to  myNameSpace = {}
    function myFunction(): void {}  ============>  function myNameSpace.myFunction() end
}
```
```typescript
/** !phantom */
namespace myNameSpace {             Translates to
    function myFunction(): void {}  ============>  function myFunction() end
}
```

## tupleReturn
**Target elements:** `(declare) function`

This decorator indicates a function returns a lua tuple instead of a table. It influences both destructing assignments of calls of that function, as well as changing the format of returns inside the function body.

**Example**
```typescript
function myFunction(): [number, string] {                function myFunction()
    return [3, "4"];                      Translates to      return {3, "4"}
}                                         ============>  end
let [a,b] = myFunction();                                local a,b = unpack(myFunction())
```
```typescript
/** @tupleReturn */
function myFunction(): [number, string] {                function myFunction()
    return [3, "4"];                      Translates to      return 3, "4"
}                                         ============>  end
let [a,b] = myFunction();                                local a, b = myFunction()
```