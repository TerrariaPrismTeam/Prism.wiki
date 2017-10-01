# How to add code that modifies vanilla

This guide assumes that you have some basic knowledge of MSIL. (It isn't hard to learn if you know C# well enough.)
It's also not a bad idea to read [this](https://github.com/TerrariaPrismTeam/Prism/wiki/Inner-workings:-Patching-Terraria.exe) first.

## 0. Preface

As opposed to other modding APIs, Prism uses code injection to modify vanilla code. This has both its benefits and drawbacks:

* Nothing has to be decompiled, speeding up the developement process (especially when a new version is released).
* It is easier to make Prism free software, because no source file patching hacks have to be done.
* Changes between vanilla version can be small, making the effort required to update minimal.

But:

* Performing code injection in the first place is relatively hard
* Geting it to work is hard
* It generally requires more effort to change something.

In order to make it easier to find out which instruction have to be changed, it is best to use [dnSpy](https://github.com/0xd4d/dnSpy), a decompiler and disassembler where one can quickly switch from MSIL disassembly to decompiled C# and vice versa. This also allows one to see which instructions correspond to the decompiled C# statements, making it easier to learn MSIL. (Decompiling the entire vanilla code isn't needed, simply navigating in the tree view is much easier.)

(Yes, I know, this invalidates the "Nothing has to be decompiled" a little, but it's still technically correct `;)`)

`dnlib` is used for injection instead of `Mono.Cecil`, as the former is more powerful. (It also serves as the backend for dnSpy.) One useful feature is that, unlike Mono.Cecil, the MSIL is actually checked when writing it to a file, so you can be sure it won't crash due to bogus MSIL if patching went successful.

When you're ready, create a new method for what you're going to edit to `Prism.Injector/Patcher/<Foo>Patcher.cs`.

## 1. Method wrapping

If you simply want to execute some code before/after a vanilla method is called, or if you want to substitute one of vanilla's methods with your own, this is the perfect tool. Simply get the `MethodDef` you're looking for (using eg. `typeDef_Foo.GetMethod("MethodIWantToHook", MethodFlags.Public | MethodFlags.Instance, new[] { optional, parameter, types, if, the, method, is, overloaded });`), and call `.Wrap()` (you can optionally supply the new name).

This will create an attachable delegate called `P_OnDoFoo`, rename the vanilla method (say, `DoFoo`) to `RealDoFoo`, create a new method called `DoFoo`, then make every vanilla method use the (new) `DoFoo` instead of `RealDoFoo`.

The new `DoFoo` does something equivalent to this:

```cs
if (P_OnDoFoo != null)
    return P_OnDoFoo(args);

return RealDoFoo(args);
```

You can now go to the last section, "Attaching to the newly created hook"

## 2. Doing more intricate stuff

Usually, the MSIL that needs to be modified is located by matching the opcodes with a predefined (i.e. hardcoded) array, and then by using an `ILProcessor` to make changes.

It usually looks like this (this specific example adds some instructions after the search array):

```cs
OpCode[] toFind =
{
    // ...
};

Instruction toInject =
{
    // ...
};

using (var ilp = aMethodDef.Body.GetILProcessor())
{
    var instr = aMethodDef.Body.FindInstrSeqStart(toFind);
    for (int i = 0; i < toFind.Length; i++) instr = instr.Next(ilp); // get the instruction at the end

    for (int i = 0; i < toInject.Length; i++)
        ilp.InsertBefore(instr, toInject[i]);
}
```

There is no "magic bullet" to solve issues like these, you simply have to look for the code you want to edit, and then do... something.

## 3. Helper methods

Some helper methods exist (in `DNHelperExtensions` and `WrapperHelperExtensions`):

* `void QuickDisasm(this CilBody, Action<string>)`/`(this MethodDef, Action<string>)`: Dump a quick disassembly of a method body to the given logger function. Useful for debugging purposes.
* `Instruction GetLdargOf(this IList<Parameter>, ushort, bool isInstance = true)`: returns the shortest possible `ldarg.*` instruction for a given parameter.
* `Code Simplify(this Code)`: Strips an opcode of its `.un`, `.s`, etc. prefixes. Can be useful to do fuzzy matching.
* `bool DNHelperExtensions.CodeEqIgnoreS(Code, Code)`: checks whether two opcodes are equal, regardless of whether the instructions are in their short form. (This equality test is used in `FindInstrSeqStart` and friends.)
* `TypeDef CreateDelegate(this DNContext, string, string, TypeSig, out MethodDef, params TypeSig[])`: creates a new delegate type with the given namespace, type, return type and parameters, and returns the `Invoke` method as an out parameter.
* `Instruction[] FindInstrSeq(this CilBody, ILProcessor p, OpCode[]<, int>)`, `Instruction FindInstrSeqStart(this CilBody, OpCode, int startIndex = 0)`: finds the first occurrence of a sequence of opcodes in a method body.
* `void ReplaceInstructions(this ILProcessor, IEnumerable<Instruction>, IEnumerable<Instruction>)`: replaces the first sequence of instructions with the second.
* `Instruction RemoveInstructions(this ILProcessor, IEnumerable<Instruction>)`/`(this ILProcessor, Instruction, int)`: removes a sequence of instructions from a method body.
* `void EmitWrapperCall(this ILProcessor, MethodDef, Instruction before = null)`: emits a call to a method (with the same parameters as the caller), optionally before a given instruction.
* `void RewireBranches(this CilBody, Instruction, Instruction)`: replaces an old branch target with a new one. Useful if the old instruction has been removed.
* `string WrapperHelperExtensions.GetOverloadedName(MethodDef)`: gets a 'safe' name of a method, to make sure no member names will cause collisions.

Two very powerful analysis methods exist, as well:

* `StackItem RecreateStack(this MethodDef, Instruction, bool sub1 = true)`: recreates the top of the stack at a given instruction. If `sub1` is false, the given instruction will be included in the calculation. (It is more often more useful when `sub1` is true, eg. when the instruction is a method call.)
* `void EnumerateWithStackAnalysis(this MethodDef, Func<int, Instruction, Stack<StackItem>, int>)`: walks over all instructions while keeping track of the stack contents (does not care about branches). For every instruction seen, a callback function is called, and the return value will be the new instruction index. (If the return value is below 0, iteration will stop. To continue normally, return the first argument.)

Note that a `StackItem` has two methods named `Pretty()` and `OriginChain()` which can be useful for debugging as well.

To see how these two methods play together, see [this code](https://github.com/TerrariaPrismTeam/Prism/blob/develop/Prism.Injector/Patcher/MainPatcher.cs#L504) (and the few methods above).

## 4. Attaching to the newly created hook

Now the `Prism.Terraria` assembly contains your delegate hook, but this won't make everything work magically!

Not that there's much to do -- simply attach a method to the delegate [in `TMain.HookWrappedMethods`](https://github.com/TerrariaPrismTeam/Prism/blob/develop/Prism/TMain.cs#L158) and you're done.

The standard place to put these methods is somewhere in the `Prism.Mods.Hooks` namespace.