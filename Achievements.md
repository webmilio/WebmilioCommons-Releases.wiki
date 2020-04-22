You can add custom libraries that behave just like normal Terraria achievements. They are also saved like normal Terraria achievements.

Currently, if a user disables and re-enables a mod, the achievements which use TRACKING (a.k.a. do 200 quests for the angler) are lost. Everything else is saved.

### CREATING A CUSTOM ACHIEVEMENT

Create a new class called `XAchievement` and **place a texture in the same folder with the same name as the class**.

Example of a very simple achievement (suppose TestAchievementItem is a simple item with a crafting recipe):
```csharp
public class XAchievement: ModAchievement
{
    public TestAchievement() : base("Achievement Name", "Achievement Description", AchievementCategory.Collector)
    {
    }


    public override void SetDefaults()
    {
        AddCondition(ItemCraftCondition.Create((short)ModContent.ItemType<TestAchievementItem>()));
        AddCondition(NPCKilledCondition.Create(NPCID.Tim));
    }
}
```

XAchievement.png:

![](https://github.com/webmilio/WebmilioCommons-Releases/blob/master/wiki/Achievements/XAchievement.png)


Empty Achievement Border (1 x 1, must be upscaled to 2 x 2) (credit to Blockaroz):

![](https://github.com/webmilio/WebmilioCommons-Releases/blob/master/wiki/Achievements/AchievementEmpty.png)

**The resulting png must be 130 x 64 (just like the example one).**


### MORE ADVANCED CONDITIONS
Here is an example for unlocking an achievement by equipping any item of a certain parent class.

Achievement class:
```csharp
public class AnyItemAchievement : ModAchievement
{
    public AnyItemAchievement() : base("Any Item Achievement", "Equip any special item", AchievementCategory.Challenger)
    {
    }

    public override void SetDefaults()
    {
            AddCompletionFlag();
    }
}
```

Item classes:
```csharp
public abstract class SpecialAchievementSpecificItem : StandardItem
{
    public override void UpdateEquip(Player player)
    {
            ModAchievement.CompleteFlag<AnyItemAchievement>(player);
    }
}
```

```csharp
public class TestSpecialAchievementItem : SpecialAchievementSpecificItem
{	
    public override void AddRecipes()
    {
        ModRecipe recipe = new ModRecipe(mod);

        recipe.SetResult(this);
        recipe.AddRecipe();
    }
}
```

Equipping any item which implements SpecialAchievementSpecificItem will unlock the achievement.