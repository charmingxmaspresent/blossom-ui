# Blossom UI Library

Blossom is a single-file Roblox UI library. The main entry point is `library.lua`.

## Load the library

In Roblox Studio, place the ModuleScript in your project and require it:

```lua
local Blossom = require(path.to.library)
```

In an environment that supports `loadstring` and `game:HttpGet`, load the raw
library URL:

```lua
local Blossom = loadstring(game:HttpGet(
    "https://raw.githubusercontent.com/charmingxmaspresent/blossom-ui/refs/heads/main/library.lua"
))()
```

## Create a window

```lua
local Window = Blossom.new({
    Title = "My UI",
    Script = "my-script.lua",
    Build = "release",
    Logo = "rbxassetid://8073107221",
    Watermark = true,
})

Window:Category("General")
local MainTab = Window:Tab({ Name = "Main", Icon = "gear" })
local Main = MainTab:Section({
    Name = "Settings",
    Icon = "cube",
    Description = "General options",
    Side = 1,
})

local Enabled = Main:Toggle({
    Name = "Enabled",
    Default = true,
    Callback = function(value)
        print("Enabled:", value)
    end,
})

return Window
```

### Window options

| Option | Description |
| --- | --- |
| `Title` | Window title. Defaults to `"Blossom"`. |
| `Script` | Script label shown in the watermark. |
| `Build` | Build label shown in the watermark. |
| `Logo` | Icon name or Roblox image URI (`"rbxassetid://..."`). Used for the sidebar and watermark logo. Defaults to the built-in `"logo"`. |
| `Watermark` | Set to `false` to omit the watermark entirely. Defaults to enabled. |
| `Theme` | Initial theme name. See `Blossom.ThemeOrder`. |
| `MenuKey` | Key that toggles the window. Defaults to `Enum.KeyCode.RightShift`. |
| `Font` | Font family name or font family value. |
| `Size` | Initial window size as a `Vector2`. |
| `MinSize` | Minimum window size as a `Vector2`. |
| `Resizable` | Set to `false` to disable resizing. Defaults to enabled. |

`Blossom` also exposes `Themes`, `ThemeOrder`, `Metrics`, and `Fonts`.

## Organize the UI

- `Window:Category(name)` adds a category heading to the sidebar.
- `Window:Tab({ Name, Icon })` creates a tab.
- `Tab:Section({ Name, Icon, Description, Side })` creates a section. `Side` is
  column 1 or 2 and defaults to 1.

Icons may be built-in names (for example `"gear"`, `"target"`, `"check"`, or
`"cube"`) or an `rbxassetid://...` image URI.

## Elements

Elements are added to a section with a table of options. Most interactive
elements accept `Name`, `Default`, `Callback`, `Flag`, and `NoSave`; the options
available for each type are listed below. Unless `NoSave = true`, values are
registered for config saving under a generated tab/section/name path, or under
the supplied `Flag`.

### Toggle

```lua
local toggle = Main:Toggle({
    Name = "Enabled",
    Default = false,
    Keybind = Enum.KeyCode.E,
    KeybindMode = "Toggle", -- or "Hold"
    Color = Color3.fromRGB(255, 100, 100),
    ColorAlpha = 0,
    Callback = function(value) end,
})

toggle:Set(true)       -- second argument `true` suppresses the callback
print(toggle.Value)
```

Options: `Name`, `Default`, `Callback`, `Keybind`, `KeybindMode`,
`KeybindName`, `Color`, `ColorAlpha`, `ColorCallback`, `Flag`, `NoSave`.
`Keybind` and `Color` add inline controls. `KeybindMode` supports `"Toggle"` and
`"Hold"`.

### Slider and range slider

```lua
local amount = Main:Slider({
    Name = "Amount",
    Min = 0,
    Max = 100,
    Default = 25,
    Decimals = 0,
    Suffix = "%",
    Callback = function(value) end,
})

local range = Main:RangeSlider({
    Name = "Range",
    Min = 0,
    Max = 100,
    Default = { 20, 80 },
    Suffix = "m",
    Callback = function(values) end, -- { low, high }
})
```

Both support `Name`, `Min`, `Max`, `Default`, `Decimals`, `Suffix`,
`Callback`, `Flag`, and `NoSave`. `Slider:Set(value, silent, animated)` and
`RangeSlider:Set({ low, high }, silent, animated)` update their values.

### Dropdown

```lua
local choice = Main:Dropdown({
    Name = "Mode",
    Options = { "One", "Two", "Three" },
    Default = "One",
    Callback = function(value) end,
})

local multiple = Main:Dropdown({
    Name = "Features",
    Options = { "A", "B", "C" },
    Default = { "A", "C" },
    Multi = true,
    Callback = function(selected) end,
})
```

Options: `Name`, `Options`, `Default`, `Multi`, `MaxRows`, `Empty`,
`Callback`, `Flag`, `NoSave`. For multi-select dropdowns, `Value` is a table
whose selected option keys are `true`. Use `dropdown:Set(value, silent)` to
change selection and `dropdown:SetOptions(options)` to replace the choices.

### Keybind and color picker

```lua
local key = Main:Keybind({
    Name = "Quick action",
    Default = Enum.KeyCode.Q,
    Mode = "Toggle",
    Callback = function() print("Pressed") end,
})
key:Set(Enum.KeyCode.R)

local color = Main:Colorpicker({
    Name = "Tint",
    Default = Color3.fromRGB(120, 180, 255),
    Alpha = 0,
    Callback = function(value, alpha) end,
})
color:Set(Color3.fromRGB(255, 0, 0), 0)
```

Keybind `Mode` can be `"Toggle"` or `"Hold"`; right-click its key chip to
change the mode. Its `Callback` runs when the key is pressed. A color picker's
callback receives the color and alpha.

### Other elements

```lua
Main:Button({
    Name = "Run",
    Callback = function() end,
})

local text = Main:Textbox({
    Name = "Player name",
    Placeholder = "Enter a name",
    Default = "",
    Callback = function(value) end,
})
text:Set("Example")

local label = Main:Label({ Name = "Status" })
label:Set("Ready")

Main:Divider()

local list = Main:Listbox({
    Name = "Players",
    Options = { "Player 1", "Player 2" },
    Height = 177,
    Empty = "No players",
    Callback = function(value) end,
})
list:SetOptions({ "Player 3" })
list:Set("Player 3")
```

## Window methods

- `Window:Notify("Message")` or
  `Window:Notify({ Text = "Message", Icon = "check", Duration = 3 })`
- `Window:Toggle()` toggles visibility; `Window:SetVisible(boolean)` sets it.
- `Window:SetSize(width, height)` resizes the window.
- `Window:ApplyTheme(name)` applies a theme;
  `Window:SetThemeColor(key, color)` updates one theme color.
- `Window:SetFont(name)` and `Window:SetTextWeight(name)` update typography.
- `Window:SaveConfig(name)`, `Window:LoadConfig(name)`,
  `Window:DeleteConfig(name)`, and `Window:ListConfigs()` manage configs.
- `Window:Destroy()` removes the window and disconnects its tracked listeners.

Config files are stored under the `Blossom` folder when file APIs are
available; otherwise, configs are kept in memory for the current session.
