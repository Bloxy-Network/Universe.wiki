# Spring Module

### Spring.new() `method`

```lua
local spring = Spring.new(instance: Instance, damping: number, frequency: number, properties: {[string]: any})
```

Creates a new Spring object

### Spring.Instance `Instance`

```lua
spring.Instance = Instance.new("Frame")
```

The spring's instance

### Spring.Damping `number`

```lua
spring.Damping = 1
```

The damping of the spring

### Spring.Frequency `number`

```lua
spring.Fequency = 1
```

The frequency of the spring

### Spring.Properties `{[string]: any}`

```lua
spring.Properties = {Position = UDim2.new(.5,0,.5,0)}
```

The animation properties of the spring

### Spring.Started `RBXScriptSignal`

```lua
-- Example

spring.Started:Connect(function()
    spring.Instance.Visible = true
end)
```

Fired when `Spring:Play()` is called

### Spring.Stopped `RBXScriptSignal`

```lua
-- Example

spring.Stopped:Connect(function()
    spring.Instance.Visible = false
end)
```

### Spring.Completed `RBXScriptSignal`

```lua
-- Example

spring.Completed:Connect(function()
    spring.Instance.Visible = false
end)
```

Fired when the spring's animation is completed

### Spring:Play() `method`

```lua
-- Example

spring.Started:Connect(function()
    print("Started")
end)

spring.Completed:Connect(function()
    print("Completed")
end)

spring:Play()
```

Plays the spring

### Spring:Stop() `method`

```lua
spring.Stopped:Connect(function()
    print("Stopped")
end)

spring:Stop()
```

Stops the spring