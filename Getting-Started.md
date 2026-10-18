# Getting Started

## 1. Install

```bash
dotnet add package RoguelikeToolkit.Entities
```

Depends only on DefaultEcs and YamlDotNet. Unity users: see the [Unity Guide](Unity-Guide).

## 2. Write a component

Components are plain classes or structs with **settable properties**. Mark them with `[Component]`.

```csharp
using RoguelikeToolkit.Entities;

[Component]
public class Health
{
    public int Max { get; set; }
    public int Current { get; set; }
}

[Component]
public class Speed
{
    public int Value { get; set; }
}
```

The component's name in templates is the type name unless you set `[Component(Name = "...")]`. Matching is case-insensitive.

## 3. Write templates

`templates.yaml`:

```yaml
EnemyBase:
  Tags: [AI, CanMove]
  Components:
    Health: { Max: 10, Current: 10 }
    Speed:  { Value: 5 }

Goblin:
  Inherits: [EnemyBase]
  Tags: [Goblin]
  Components:
    Health: { Max: 15, Current: 15 }
```

## 4. Load and spawn

```csharp
using DefaultEcs;
using RoguelikeToolkit.Entities.Repository;
using RoguelikeToolkit.Entities.Factory;

var world = new World();
var repository = new EntityTemplateRepository();
repository.LoadTemplateFolder("path/to/templates");   // .yaml and .json

var factory = new EntityFactory(repository, world);
if (factory.TryCreate("Goblin", out Entity goblin))
{
    var hp = goblin.Get<Health>();
}
```

> **Inheritance replaces whole components, not single fields.** Goblin's `Health` above fully replaces EnemyBase's `Health`, so set every field you care about.

## Next steps

- Learn the full file syntax in the [Template Reference](Template-Reference).
- Turn on typo warnings: `EntityDiagnostics.WarningHandler = m => Console.WriteLine(m);` (see [Troubleshooting](Troubleshooting-and-FAQ)).
