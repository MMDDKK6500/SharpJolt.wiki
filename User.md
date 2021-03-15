```cs
using GamejoltAPI.Core;
using GamejoltAPi.Users;

GJCore Core = GJCore("Game_ID", "Private_Key");
GJUser User = GJUser(Core, "MMDDKK", "UserToken");
```

Now you can auth with Auth()
```cs
using GamejoltAPI.Core;
using GamejoltAPi.Users;

GJCore Core = GJCore("Game_ID", "Private_Key");
GJUser User = GJUser(Core, "MMDDKK", "UserToken");

Console.WriteLine(User.Auth());
```

Or use Fetch()

```cs
using GamejoltAPI.Core;
using GamejoltAPi.Users;

GJCore Core = GJCore("Game_ID", "Private_Key");
GJUser User = GJUser(Core, "MMDDKK", "UserToken");

Console.WriteLine(User.Fetch("User_ID"));
```