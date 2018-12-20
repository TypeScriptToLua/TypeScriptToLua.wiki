# Assignment Errors
One of the key differences between TypeScript and Lua is how function context is handled.

In TypeScript, all functions can be called with the dot '.' operator and whatever is on the left side of that will be passed implicitly as 'this' into the function.

In Lua, functions must explicitly declare that they take a 'self' parameter and should be called with a colon ':' operator, if they do.

As a result of this, assigning functions with context (methods) to function types without context (functions) and vice-versa is not allowed, as this would cause parameters to be passed incorrectly when called. A common case where this may occur is passing callbacks:
```ts
declare class Foo {
    bar(s: string): void;
}

declare function takesCallback(callback: (s: string) => void);

const foo = new Foo();
takesCallback(foo.bar); // Error: Unsupported conversion from method to function. To fix, wrap the method in an arrow function.
```

This throws an error because if takesCallback called bar, it would do so without passing an initial 'self' parameter. This can be easily fixed simply by wrapping the call in an arrow function:
```ts
takesCallback(s => foo.bar(s));
```

Another case that may produce an error is assigning a new function to a method:
```ts
function newBar(s: string) { ... }
foo.bar = newBar; // Error: Unsupported conversion from function to method. To fix, wrap the function in an arrow function or declare the function with an explicit 'this' parameter.
```
Here, newBar does not have a context and would be called with an extra argument if accessed from foo. Wrapping in an arrow function will also work in this case:
```ts
foo.bar = s => newBar(s);
```
The reason this works is because TSTL infers that the arrow function should take a context since it is being assigned to a method. Here's the transpiled output:
```lua
foo.bar = function(_, s) return newBar(s) end
```

# Explicitly Declaring 'this'
An alternative to using arrow functions is to explicitly declare the context of a function:
```ts
function newBar(this: Foo, s: string) { ... }
foo.bar = newBar; // No error
```
This informs TSTL that newBar is a method and should have a self parameter in the transpiled code.

You can also declare a method without a context:
```ts
declare class Foo {
    bar(this: void, s: string): void;
}
```
Declaring 'this' as 'void' informs TSTL that a method should not be transpiled with a 'self' parameter. This is useful when writing declarations for Lua libraries where classes have methods that should not be called with a colon.

# Edge-cases

## Arrow functions
In some cases, wrapping a call in an arrow function will not resolve the unsupported conversion error. To address this, you must use a function expression with an explicit 'this' parameter.

For example, functions declared in array and tuple literals are unable to detect the correct function context:
```ts
interface FooMethod {
    (this: Foo, s: string): string;
}
function func(s: string) { ... }
const a: FooMethod[] = [s => func(s)]; // Error: Cannot convert function to method
```
```ts
const a: FooMethod[] = [function(this: Foo, s) { func(s); }]; // Works
```

Also, functions declared in object literals:
```ts
interface Foo {
    bar(this: void, s: string);
}
const foo = {
    bar: (s) => { ... } // Error: cannot convert method to function
};
```
```ts
const foo = {
    bar(this: void, s) { ... } // Works
}
```

## Overloads
If a function is overloaded and the signatures differ in context type, you can not assign them:
```ts
function bar(s: string, n: number): void;
function bar(this: Foo, s: string);
takesMethod(bar); // Error: Unsupported assignment of mixed function/method overload. Overloads should either be all functions or all methods, but not both.
```
It's best practice to avoid overloads with different context types.
