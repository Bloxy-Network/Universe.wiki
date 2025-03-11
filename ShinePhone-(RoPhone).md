<div align="center">

<img src="https://github.com/user-attachments/assets/a77ce572-f10f-4b52-8070-86db96c3ea6f" width=25%>

# ShinePhone API

</div>

---

# Classes

## Phone

### Phone.Initialize()

Use the `Phone.Initizalize()` method to setup the device.

```lua
local Phone = require(Universe:WaitForChild("Phone"))
Phone.Initialize(phoneSettings, dataRemote)
```

### Phone.RegisterApp()

Register custom apps with the built-in `Phone.RegisterApp()` method.

```lua
Phone.RegisterApp(appName: string, appFrame: CanvasGroup, iconId: number)
```

### Phone.Island

An [`Island`]() object.

### Phone.Gesture

A [`Gesture`]() object.