# `this` vs `self`
One of the key differences between TypeScript and Lua is how function context is handled.

In TypeScript, all functions can be called with the dot `.` operator and whatever is on the left side of that will be passed implicitly as `this` into the function.

In Lua, functions must explicitly declare that they take a `self` parameter and should be called with a colon `:` operator, if they do.

To ensure compatibility, all Lua functions are transpiled with an initial `self` parameter. This includes global functions, namespace functions, arrow functions, etc...

Sometimes you may need to declare functions from a library or api that don't expect to receive this initial parameter. For example, in Lua's own api, simply declaring `math.abs` like this would not work:
```typescript
declare namespace math {
    export function abs(x: number): number;
}
               Translates to
math.abs(-1);  ============>  math:abs(-1)
```
The function does not expect to be called with a colon and this would cause a runtime error.

In order to declare that a function does not take an initial `self` argument, it must be declared with an explicit `this: void` parameter, like this:
```typescript
declare namespace math {
    export function abs(this: void, x: number): number;
}
               Translates to
math.abs(-1);  ============>  math.abs(-1)
```

If you wish to declare that an entire namespace, class or interface's functions do not take a `self` argument, you can use the [@noSelf](https://github.com/TypeScriptToLua/TypeScriptToLua/wiki/Compiler-Directives#noself) directive. There is also a [@noSelfInFile](https://github.com/TypeScriptToLua/TypeScriptToLua/wiki/Compiler-Directives#noselfinfile) directive to affect all functions within a file.

# Assignment Errors
Functions that have a `self` parameter cannot be assigned to functions that do not, and vice-versa. A common case where this may occur is passing a callback to an api that expects a function that does not take a `self` argument:
```ts
declare function takesCallback(callback: (this: void, s: string) => void);

function foo(s: string) {}
takesCallback(foo); // Error: Unable to convert function with a 'this' parameter to function with no 'this'. To fix, wrap in an arrow function, or declare with 'this: void'.
```

This throws an error because if takesCallback called foo, it would do so without passing an initial 'self' parameter. This can be easily fixed simply by wrapping the call in an arrow function:
```ts
                             Translates to
takesCallback(s => foo(s));  ============>  takesCallback(function(s) return foo(nil, s) end)
```

The reason this works is because TypeScriptToLua infers whether the arrow function should take a `self` parameter or not based on the type it's being assigned to.

## Overloads
If a function is overloaded and the signatures differ in context type, you can not assign them:
```ts
declare function takesFunction(f: Function): void;

declare function bar(this: void, s: string, n: number): void;
declare function bar(s: string);

takesFunction(bar); // Error: Unsupported assignment of function with different overloaded types for 'this'. Overloads should all have the same type for 'this'.
```
It's best practice to avoid overloads with different context types.

# Notes
- To explicitly specify that function *should* take a `self` argument, declare it with `this: any`. This is useful when using the [@noSelf](https://github.com/TypeScriptToLua/TypeScriptToLua/wiki/Compiler-Directives#noself) directives.
- When a stand-alone function is called, `_G` (Lua's global table) will be passed as the first argument, unless Javascript's 'strict' mode is enabled in Typescript's options. In this case, `nil` will be passed.