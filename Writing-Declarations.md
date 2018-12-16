The real power of the transpiler is unlocked when combining it with declarations for your target environment. Declarations tell TypeScript which Lua API is available in your target context.

If you need tips or help writing declarations, feel free to join our Discord: https://discord.gg/BWAq58Y

#### Table of Contents
* [Directives](#compiler-directives)
* [Operator overloads](#operator-overloads)
* [Namespaces](#module-declarations)

# Compiler Directives
See: [Compiler Directives wiki page](https://github.com/Perryvw/TypescriptToLua/wiki/Compiler-Directives)

TypeScript and Lua are different languages, so it is unavoidable we have to put some extra effort into declaring a Lua interface in TypeScript. To make your declarations more accurate to the Lua API, the transpiler supports different directives that signals how to translate certain code elements to Lua.

For example, using `/** @tupleReturn */` lets the transpiler know the function returns a Lua Tuple instead of a list:
```ts
// Without directive
function someFunction(): [string, number] {                   function someFunction()
    return ["3", 5];                           ===>               return {"3", "5"}
}                                                             end
```
```ts 
// With directive
/** @tupleReturn */
function someFunction(): [string, number] {                   function someFunction()
    return ["3", 5];                           ===>               return "3", "5"
}                                                             end
```

For a full overview of all supported directives, see the [Compiler Directives wiki page](https://github.com/Perryvw/TypescriptToLua/wiki/Compiler-Directives).

# Operator overloads
Lua supports overloading of mathematical operators such as `+`, `-` or `*`. Since TypeScript does not support operator overloading in its type system this is hard to replicate. Unfortunately this is not something that can be fixed properly right now without forking off our custom TypeScript version.

There is however a workaround that works decently: If you declare a type as intersection type with `number` it will inherit all mathematical operators. For example:
```ts
declare interface IVector {
    x: number;
    y: number;
    dot(v: Vector): number;
    cross(v: Vector): Vector;
}

type Vector = IVector & number;

declare function Vector(x: number, y: number): Vector;

const v1 = Vector(3, 4);
const v2 = Vector(4, 5);
const v3 = v1 * 4 as Vector;
const d = v3.dot(v2); 
```

# Module declarations

You can use `declare namespace` to create definitions for Lua modules. This allows support for the "dot syntax".

```ts
declare namespace table {

  function concat(list: (string | number)[], sep?: string, i?: number, j?: number): string;

  function insert<T>(list: T[], value: T): void;
  function insert<T>(list: T[], pos: number, value: T): void;

  ...
}

```
