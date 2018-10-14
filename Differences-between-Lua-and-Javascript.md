# Differences between Lua and Javascript
TypeScript used can be compiled to Lua using TypeScriptToLua, but since the input is still valid TypeScript it can also still be compiled to Javascript with the default TypeScript workflow.
This project aims for both compilation results to have the same behavior as much as possible, but not at all costs. Since TypeScript is based on JavaScript it also inherited some of the quirks in JavaScript that are not present in Lua. This is where behavior between Lua and JavaScript compilation targets diverge. TypeScriptToLua aims to keep identical behavior as long as **sane** TypeScript is used: if JavaScript-specific quirks are used behavior might differ.

Below are some of the cases where resulting Lua intentionally behaves different from compiled JS.

## True/False values
JavaScript and Lua differ in what they evaluate to true/false. TypeScriptToLua adheres to the Lua evaluations. Therefore there is also no difference between `==` and `===` when compiling to Lua, all comparisons are strict (`===`).

### JavaScript:
* `false` -> `false`
* `undefined` -> `false`
* `null` -> `false`
* `NaN` -> `false`
* `""` -> `false`
* `0` -> `false`
* Everything else -> `true`

### TypeScriptToLua (Lua)
* `false` -> `false`
* `undefined` (translates to `nil`) -> `false`
* `null` (translates to `nil`) -> `false`
* `NaN` (translates to `nil`) -> `false`
* `""` -> `true`
* `0` -> `true`
* Everything else -> `true`