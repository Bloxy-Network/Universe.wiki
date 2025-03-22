## Phone `class`

### Phone.Initialize() `method`

Use the `Phone.Initizalize()` method to setup the device.

```lua
local Phone = require(Universe:WaitForChild("Phone"))
Phone.Initialize(player, phoneSettings, dataRemote)
```

### Phone.RegisterApp() `method`

**Returns** [`App`](#app-class)

Register custom apps with the built-in `Phone.RegisterApp()` method.

```lua
local app = Phone.RegisterApp(appName: string, appFrame: CanvasGroup, imageId: number, theme: "Light" | "Dark")
```

### Phone.GetApp() `method`

**Returns** [`App`](#app-class)

Get any app with a special search parameter.

```lua
local app = Phone.GetApp(searchParameter: string | CanvasGroup | GuiButton)
```

### Phone.Apps `{`[`App`](#app-class)`}`

A dictionary of every app that has been registered to the phone. The order of apps in the dictionary is the order in which the apps were registered.

### Phone.Notifications {Notification}

### Phone.Island [`Island`](#island-class)

## App `class`

> Note: This class should never need to be required directly from anywhere other than the [Phone](#phone) Module. Generally, the App object should always be retrieved from [`Phone.RegisterApp()`](#phoneregisterapp-method) or [`Phone.GetApp()`](#phonegetapp-method)

### App.Name [`string`]()

The name of the specific app.

### App.Frame [`CanvasGroup`]()

The app's main frame.

### App.Button [`GuiButton`]()

The app's button on the home screen.

### App.Theme `"Light" | "Dark"`

### App:Open() `method`

Method for managing the opening of the app.

### App:Close() `method`

Method for managing the closing of the app.

### App.ButtonClicked [`RBXScriptSignal`]()

### App.Opened [`RBXScriptSignal`]()

## Island `class`

> Note: This class should never need to be required directly from anywhere other than the [Phone](#phone) Module. Generally, the Island object should always be retrieved from [`Phone.Island`](#phoneisland-island)

### Island.new() `method`

**Returns** [`Island'](#island-class)

Island objects are automatically created after calling [`Phone.Initialize()`](). There should never be a reason to create a new Island object.

```lua
local island = Island.new()
```

### Island.Frame `CanvasGroup`

### Island.Complete `boolean`

### Island.MediaPlaying `boolean`

### Island.Sound [`Sound`]()

### Island:Notify() `method`

Send a notification to the island frame.

```lua
island:Notify(title: string, description: string, imageId: number, durationOverride: number)
```

### Island:AddMedia() `method`

Add media to the island.

```lua
island:AddMedia(title: string, author: string, icondId: number, sound: Sound)
```

### Island.SoundChanged [`RBXScriptSignal`]()

## Gesture `class`

### Gesture.new() `method`

Gesture objects are automatically created after calling [`Phone.Initialize()`](). There should never be a reason to create a new Gesture object.

```lua
local gesture = Gesture.new()
```

### Gesture.Button [`GuiButton`]()

### Gesture.ButtonClicked [`RBXScriptSignal`]()

## Homescreen `class`

### Homescreen.new()

Homescreen objects are automatically created after calling [`Phone.Initialize()`](). There should never be a reason to create a new Homescreen object.

### Homescreen.Frame `CanvasGroup`

### Homescreen.Background `ImageLabel`

### Homescreen.Dock [`Dock`]()

### Homescreen.InfoBar [`InfoBar`]()

### Homescreen.Pages = `{`[`Page`]()`}`

### Homescreen:AddPage() `method`

### Homescreen:AddAppButton() `method`

### Homescreen.PageAdded `RBXScriptSignal`

### Homescreen.AppButtonAdded `RBXScriptSignal`

### Homescreen.AppButtonDocked `RBXScriptSignal`

## Dock `class`

### Dock.new() `method`

### Dock.Apps `{`[App]()`}`

### Dock.Grid [`Grid`]()

### Dock:AddAppButton() `method`

## InfoBar `class`

### InfoBar.new() `method`

### InfoBar.Button `GuiButton`

### InfoBar.Dots `{`[`GuiButton`]()`}`

### InfoBar:AddPageDot() `method`

## Page `class`

### Page.new() `method`

Creates a new Page object.

```lua
local page = Page.new()
```

### Page.Frame `Frame`

### Page.Grid `{`[`Grid`]()`}`

### Page.AppButtons `{`[`GuiButton`]()`}`

### Page:AddAppButton() `method`

```lua
local added = page:AddAppButton(appButton: GuiButton)
```

### Page:RemoveAppButton() `method`

```lua
page:RemoveAppButton(appButton: GuiButton)
```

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