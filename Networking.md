The statement below belongs in your Mod class. It tells the library to handle networking for you.
```csharp
public override void HandlePacket(BinaryReader reader, int whoAmI)
{
    NetworkPacketLoader.Instance.HandlePacket(reader, whoAmI);
}
```
<br>

Here is a simple example packet class
```csharp
public sealed class PlayerParagliderStatePacket : ModPlayerNetworkPacket<TLoZPlayer>
{
    public bool IsParagliding
    {
        get => ModPlayer.Paragliding;
        set => ModPlayer.Paragliding = value;
    }
}
```
<br>
To send the packet, you need to use

```
if (player == Main.LocalPlayer)
    new PlayerParagliderStatePacket().Send();
```

or you can use
```csharp
this.SendIfLocal<PlayerParagliderStatePacket>();
```
<br>

You can also find a more complex example [here](https://github.com/dbtr/DBT/blob/master/Network/Transformations/PlayerTransformedPacket.cs).