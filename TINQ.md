## TERRARIA-INTEGRATED QUERY

Tinq is a set of extension methods designed to alleviate the checking of entities (notably `.active` and ` == null`). It is used in the same fashion as [Microsoft's Linq](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/) and can be used in conjunction with it.

The term `Entity` refers to any classes that is a child of the `Entity` class, notably:
* `Player`
* `NPC`
* `Item` (being an item on the ground)
* `Projectile`

#### EXAMPLES
Setting all active players' health to 100 without the extensions:
```csharp
for (int i = 0; i < Main.player.Length; i++)
{
  Player player = Main.player[i];

  if (player == null || !player.active)
    continue;

  player.statLife = 100;
}
```

Setting all active players' health to 100 with the extensions:
```csharp
Main.player.Active().Do(p => p.statLife = 100)

// Can also be written this way:
Main.player.DoActive(p => p.statLife = 100)
```

##### USING LINQ
Mixing Linq with Tinq:
```csharp
Main.npc.Active().Where(n => n.type == NPCID.EyeOfCthulhu);

// Or simply:
IEnumerable<string> activeBossNames = Main.npc.WhereActive(n => n.boss).Select(n => n.FullName);
```