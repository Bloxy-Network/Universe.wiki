## Phone `class`

### Phone.Initialize() `method`

Use the `Phone.Initizalize()` method to setup the device.

```lua
local Phone = require(Universe:WaitForChild("Phone"))
Phone.Initialize(player, phoneSettings, dataRemote)
```

### Phone.RegisterApp() `method`

**Returns** [`App`](## App.Name `string`)

Register custom apps with the built-in `Phone.RegisterApp()` method.

```lua
local app = Phone.RegisterApp(appName: string, appFrame: CanvasGroup, imageId: number, theme: "Light" | "Dark")
```

### Phone.GetApp() `method`

**Returns** [`App`](## App.Name `string`)

Get any app with a special search parameter.

```lua
local app = Phone.GetApp(searchParameter: string | CanvasGroup | GuiButton)
```

### Phone.PushNotification() `method`

Push notifications with a simple built-in function.

```lua
Phone.PushNotification(app: App, title: string, description: string, imageId: number, theme: "Light" | "Dark", islandSize: "Large" | "Small" | "Square")
```

### Phone.PlayMedia() `method`

**Returns** [`Sound`](https://create.roblox.com/docs/en-us/reference/engine/classes/Sound)

`Phone.PlayMedia()` is the official way to play media on a device.

```lua
local sound = Phone.PlayMedia(title: string, author: string, iconId: number, soundId: number)
```

### Phone.Apps `{[App](## App.Name `string`)}`

### Phone.Notifications

## App `class`

### App.Name `string`

### App.Frame `CanvasGroup`

### App.Button `GuiButton`

### App:Open() `method`

### App:Close() `method`

## Examples

### Initialize Phone

```lua
-- @ScriptType: LocalScript

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Universe = ReplicatedStorage:WaitForChild("Universe")
local Phone = require(Universe:WaitForChild("RoPhone"):WaitForChild("Phone"))

Phone.Initialize()
```

### Register App

AppScript.lua

```lua
-- @ScriptType: LocalScript

local AppModule = require(script.Parent:WaitForChild("AppModule"))
AppModule.RegisterApp()
```

AppModule.lua

```lua
-- @ScriptType: ModuleScript

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Universe = ReplicatedStorage:WaitForChild("Universe")
local Phone = require(Universe:WaitForChild("RoPhone"):WaitForChild("Phone"))

local APP_NAME = "ExampleApp"
local APP_FRAME = script.Parent :: CanvasGroup
local APP_ICON = 0 :: number
local APP_THEME = "Dark" :: "Light" | "Dark"

local AppModule = {}

function AppModule.RegisterApp()
    AppModule.App = Phone.RegisterApp(APP_NAME, APP_FRAME, APP_ICON, APP_THEME)
end

return AppModule
```

### Play Media

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Universe = ReplicatedStorage:WaitForChild("Universe")
local Phone = require(Universe:WaitForChild("RoPhone"):WaitForChild("Phone"))

local TITLE = "Example Media"
local AUTHOR = "Example Author"
local ICON_ID = 0
local SOUND_ID = 0

-- The sound will automatically start playing
local sound = Phone.PlayMedia(TITLE, AUTHOR, ICON_ID, SOUND_ID)

sound:Pause() -- Manually pause the sound
sound:Resume() -- Manually resume the sound

sound:Stop() -- Destroys sound and closes media player
```