AutoSave was originally introduced as a feature supported by the `BetterModPlayer` class. This is still the case when it comes to `ModPlayers` but is now also supported by it's children and any type of 'data saving'. This is accomplished by dynamically registering [TagSerializers](https://github.com/webmilio/WebmilioCommons-Releases/wiki/AutoSave) for every type that implements the `[Save]` attribute.

### BetterModPlayer Saving
Since this is extremely simple, this example won't go into many details. First, your `ModPlayer` class must implement the `BetterModPlayer` class. Once that's done, any **property** or **field** marked with the `[Save]` attribute will be automatically saved/loaded upon the ModPlayer's save or load method being called. You're able to add to this behavior with the help of `PreSave`, `PreLoad`, `ModSave`, `ModLoad`.

OF NOTE: Properties **must** have a **public setter and getter** to work with the save feature.

```csharp
public class TestPlayer : BetterModPlayer
{
    protected override void ModLoad(TagCompound tag)
    {
        if (TestHealth == -1)
            TestHealth = Player.statLife;
    }

    [Save]
    public int TestHealth { get; set; } = -1;
}
```

A more complicated example making use of the new all-class save feature:

```csharp
public class TestPlayer : BetterModPlayer
{
    public override void PreUpdateMovement()
    {
        TestData.X = Player.position.X;
        TestData.Data.Y = Player.position.Y;
    }

    [Save]
    public TestData TestData { get; set; } = new()
    {
        X = 6,
        Data = new()
        {
            Y = 3
        }
    };
}
```
```csharp
[Save]
public class TestData
{
    [Save] public float X { get; set; }

    [Save] public TestData2 Data { get; set; }
}
```

```csharp
[Save]
public class TestData2
{
    [Save] public float Y { get; set; }
}
```

The example above displays how it's possible to have custom classes inside of custom classes.