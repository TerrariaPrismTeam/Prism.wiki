# Inner workings: Patching Terraria.exe

## Intro

Terraria is written in C#, and thus uses the .NET or Mono runtime. When C# code is compiled, it is not compiled to machine code, but a bytecode language ('in-between-language'): CIL (Common Intermediate Language, formerly called MSIL or Microsoft Intermediate Language, also simply called 'IL'). Bytecode languages such as CIL are higher-level than machine code (they still have types, methods and variables), but not as high-level as C# and the like (it does n't have 'expressions' such as `(1+2)*3`, but it uses a stack to operate instead.

### dnlib

**dnlib** is a library that can be used to read, modify and write CIL assemblies. For Terraria 1.3.0, Prism used Mono.Cecil, but we migrated to dnlib as it is more powerful and has CIL checking before writing the modified assembly to disk.

## Patching passes

Patching `Terraria.exe` to `Prism.Terraria.dll` consists of several passes.

### Publicify

All private, 'hidden' variables and methods are first made public, for ease-of-use.

The code that calls all of these passes (and thus controls the whole patching process) can be found [here](https://github.com/TerrariaPrismTeam/Prism/blob/develop/Prism.Injector/Patcher/TerrariaPatcher.cs#L148).

### IL injection

The biggest pass consists of injection custom IL code. It is used to remove limitations (e.g. maximum player HP) and allow for the injection of custom content.

#### Fix bogus entries

The Terraria assembly contains some bogus things, such as a field and property with the same name in the same class. This needs to be fixed before it can be used from other languages.

Terraria 1.3.0.8's version number was internally still 1.3.0.7, so that had to be fixed, too.

#### Method wrapping

Method wrapping is an action that substitutes a vanilla method with a fake one that calls in to Prism code to execute custom code.

This is the most used method to create [IL hooks](/TerrariaPrismTeam/Prism/wiki/Distinction-between-various-types-of-hooks.).

If you encounter `Real...` methods or things starting with `P_`, do not use them (unless you really know what you're doing), as these are required for Prism to work.

### Optimize

The next pass is to optimize IL code so it requires less disk space.

### Check IL, write

Finally, the IL is checked for bogus instructions, then `Prism.Terraria.dll` is written to disk.