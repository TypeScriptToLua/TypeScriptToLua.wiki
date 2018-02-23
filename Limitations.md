There are certain features of Typescript, that are either not allowed or limited. The following is a list of limitations.

### Default Exports/Imports

Default exports are not allowed, this keeps the module translation simple and promotes clarity (https://palantir.github.io/tslint/rules/no-default-export/)

### String functions

Not all string functions are supported. The supported functions are:

* indexOf
* substring
* replace

#### string.replace

Regular expressions in calls to `string.replace` are not supported. You can use Lua's Pattern strings (https://www.lua.org/pil/20.2.html) instead.

### array.push

Passing multiple values to `array.push` is not supported.

### Iterating an array with `for ... in`

Not allowed.