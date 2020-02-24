### CUSTOM DEATH MESSAGES
If you don't like the vanilla way of doing death messages, you can simply implement `IOverridesPlayerDeathMessage` on any classes which extends `ModNPC` and `ModProjectile`.

Example with PartyZombie from ExampleMod (tModLoader):
```csharp
public class PartyZombie : ModNPC, IOverridesPlayerDeathMessage
{
    ...
    
    public string GetDeathMessage(Player player, double damage, int hitDirection, bool pvp, PlayerDeathReason damageSource)
    {
        return $"Wow amazing {damage}.";
    }
}
```