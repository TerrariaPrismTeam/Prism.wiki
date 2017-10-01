# Distinction between various types of hooks.

Prism has different concepts that all have the name 'hook'. This page tries to add some clarity.

## IL hooks

IL hooks are .NET delegates that are injected by the patcher. Prism then 'hooks' to these delegates to execute code. One can always 'hook' to these delegates from a mod, but it is better to use Mod hooks instead.

These are the `P_OnFoo` fields you might see in vanilla classes.

## Prism hooks

Prism hooks are the event handlers that are 'hooked' to injected IL hooks. These are only used (and visible) internally and are usually defined somewhere in `Prism.Mods.Hooks`. Most of these call a mod hook by using an entity's BHandler, which reside in `Prism.Mods.BHandlers`.

## Mod hooks

Mod hooks are overrideable methods in `ObjectBehaviour`s. When an `ObjectBehaviour` is attached to a `BehaviourHandler`, the overridden methods are collected and stored as .NET delegates. These delegates are usually called from Prism hooks.