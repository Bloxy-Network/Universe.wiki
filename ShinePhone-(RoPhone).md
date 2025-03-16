<div align="center">

<img src="https://github.com/user-attachments/assets/a77ce572-f10f-4b52-8070-86db96c3ea6f" width=25%>

# ShinePhone API

</div>

---

## Phone

### Phone.Initialize()

Use the `Phone.Initizalize()` method to setup the device.

```lua
local Phone = require(Universe:WaitForChild("Phone"))
Phone.Initialize(player, phoneSettings, dataRemote)
```

### Phone.RegisterApp()

Register custom apps with the built-in `Phone.RegisterApp()` method.

```lua
Phone.RegisterApp(appName: string, appFrame: CanvasGroup, imageId: number, theme: Theme, aspectRatio: number)
```

### Phone.GetApp()

Get any app with a special search parameter.

```lua
local app = Phone.GetApp(searchParameter: string | CanvasGroup | GuiButton)
```

### Phone.PushNotification()

Push notifications with a simply built-in function.

```lua
Phone.PushNotification(app: App, title: string, description: string, imageId: number, theme: "Light" | "Dark", islandSize: "Large" | "Small" | "Square")
```