# Rectangle.spoon

Move and resize windows.
Inspired by [Rectangle](https://github.com/rxhanson/Rectangle) app.

## Install
```bash
mkdir -p ~/.hammerspoon/Spoons
git clone https://github.com/forkd4x/Rectangle.spoon.git ~/.hammerspoon/Spoons/Rectangle.spoon
```

## Configure
Add to `~/.hammerspoon/init.lua`
```lua
hs.loadSpoon("Rectangle")

local mods = { "ctrl", "cmd" }
spoon.Rectangle:bindHotkeys({
  top_left    = { mods, "q" },  top_half    = { mods, "w" },  top_right    = { mods, "e" },
  left_half   = { mods, "a" },  center_half = { mods, "s" },  right_half   = { mods, "d" },
  bottom_left = { mods, "z" },  bottom_half = { mods, "x" },  bottom_right = { mods, "c" },
  maximize    = { mods, "f" },  almost_max  = { mods, "g" },  max_height   = { mods, "9" },
  center      = { mods, "0" },  smaller     = { mods, "-" },  larger       = { mods, "=" },
  focus_left  = { mods, "h" },  focus_right = { mods, "l" },
  focus_up    = { mods, "k" },  focus_down  = { mods, "j" },  focus_under =  { mods, "i" },
})

-- Add 10 pixel gap around/between windows (optional)
spoons.Rectangle:config({ margins = 10 })
```
