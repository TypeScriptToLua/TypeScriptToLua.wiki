## TODO this is partially outdated

We currently aim to support all 5.x versions of Lua, aswell as Lua JIT.

The following inheritance tree is used to overwrite version specific features.
```
Transpiler.ts supports all 5.0 features
Each subclass can overwrite/extend features of the previous version

      5.0 (Transpiler.ts)   
               |
      5.1 (Transpiler.51.ts)
               |
              5.2
               |
           |-------|
          5.3    JIT
```

This allows us to keep code duplication to a minimum.
