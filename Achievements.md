You can add custom libraries that behave just like normal Terraria achievements. They are also saved like normal Terraria achievements.

Currently, if a user disables and re-enables a mod, the achievements which use TRACKING (a.k.a. do 200 quests for the angler) are lost. Everything else is saved.

### CREATING A CUSTOM ACHIEVEMENT

Create a new class called `XAchievement` and place a texture in the folder with the same name as the class.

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
    }
}
```

XAchievement.png:

![](https://github.com/webmilio/WebmilioCommons-Releases/blob/master/wiki/Achievements/XAchievement.png)


Empty Achievement Border (1 x 1, must be upscaled to 2 x 2) (credit to Blockaroz):

![](https://github.com/webmilio/WebmilioCommons-Releases/blob/master/wiki/Achievements/AchievementEmpty.png)