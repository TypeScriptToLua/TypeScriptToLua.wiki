The real power of the transpiler is unlocked when combining it with declarations for your target environment. Declarations tell TypeScript which Lua API is available in your target context.

If you need tips or help writing declarations, feel free to join our Discord: https://discord.gg/BWAq58Y

#### Table of Contents
* [Directives](#compiler-directives)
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

# Module declarations

You can use `declare namespace` to create definitions for Lua modules. This allows support for the "dot syntax".

```
declare namespace table {

  function concat(list: (string | number)[], sep?: string, i?: number, j?: number): string;

  function insert<T>(list: T[], value: T): void;
  function insert<T>(list: T[], pos: number, value: T): void;

  ...
}

```
