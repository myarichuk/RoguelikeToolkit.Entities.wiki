# RoguelikeToolkit.Entities

Data-driven entity templates for [DefaultEcs](https://github.com/Doraku/DefaultEcs): describe entities in YAML/JSON, inherit and compose them, spawn them into a `World`.

## Start here

1. **[Getting Started](Getting-Started)** – install, first template, first spawn (5 minutes)
2. **[Template Reference](Template-Reference)** – every key a template file understands, `Inherits`, `$ref`, `$merge-ref`, embedded entities
3. **[Components](Components)** – writing component classes, `[Component]`, global components, value conversion, dice
4. **[Scripting](Scripting)** – optional Jint package for data-driven behavior
5. **[Unity Guide](Unity-Guide)** – UPM install, IL2CPP and code stripping
6. **[Recipes](Recipes)** – save/load, modding, querying, spawning at scale
7. **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** – common errors and what they mean

## Which package do I need?

| Need | Package |
|---|---|
| Templates, factory, dice | `RoguelikeToolkit.Entities` |
| JavaScript behavior in templates | `RoguelikeToolkit.Entities.Scripting.Jint` (adds Jint) |

Targets `net10.0` and `netstandard2.1`. MIT licensed. Source and API docs: [repository README](https://github.com/myarichuk/RoguelikeToolkit.Entities#readme).
