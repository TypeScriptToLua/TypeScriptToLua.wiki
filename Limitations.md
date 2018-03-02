There are certain features of Typescript, that are either not allowed or only partially supported. The following is a list of limitations.

### Default Exports/Imports

Default exports are not allowed, this keeps the module translation simple and promotes clarity (https://palantir.github.io/tslint/rules/no-default-export/)

### String functions

Not all string functions are supported. The supported functions are:

* indexOf
* substring
* replace <sup>[[1](#stringreplace)]</sup>
* charAt
* split
* toLowerCase
* toUpperCase

#### string.replace

Regular expressions in calls to `string.replace` are not supported. You can use Lua's Pattern strings (https://www.lua.org/pil/20.2.html) instead.

### Array functions

Not all array functions are supported. The supported functions are:

* push<sup>[[2](#arraypush)]</sup>
* forEach
* map
* filter
* some
* every
* slice
* splice
* join
* indexOf

#### array.push

Passing multiple values to `array.push` is not supported.

### Bit Operations

Bit operations require Lua `< 5.3`

For `JIT` the LuaBitOp module (http://bitop.luajit.org) is required.

### Try/Catch & Throw

Basic support exists, but you are only allowed to throw string literals.

### Iterating an array with `for ... in`

Not allowed.