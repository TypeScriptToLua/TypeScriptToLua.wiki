TODO

#### Table of Contents
* [Namespaces](#moduledeclarations)

## Module declarations

You can use `declare namespace` to create definitions for Lua modules. This allows support for the "dot syntax".

```
declare namespace table {

  function concat(list: (string | number)[], sep?: string, i?: number, j?: number): string;

  function insert<T>(list: T[], value: T): void;
  function insert<T>(list: T[], pos: number, value: T): void;

  ...
}

```
