
```cs
using GamejoltAPI.Core;

GJCore Core = new GJCore("Game_ID", "Private_Key");
```

With the Core created, you can get the time with GetTime()

```cs
using GamejoltAPI.Core;

GJCore Core = new GJCore("Game_ID", "Private_Key");

Console.WriteLine(GJCore.GetTime())
```