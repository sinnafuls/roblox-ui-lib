# roblox-ui-lib

Fork of the informant.wtf (Octohook) Drawing UI library.

```lua
local library = loadstring(game:HttpGet("https://raw.githubusercontent.com/sinnafuls/roblox-ui-lib/main/source.lua"))({ cheatname = "MyHub", gamename = "MyGame" })
library:init()
local window = library.NewWindow({ title = "My Hub", size = UDim2.new(0, 525, 0, 600) })
library:CreateSettingsTab(window)
```

Changes from upstream:
- Built-in signal class (the upstream import URL is dead).
- The menu never blocks input: no full-screen or window blocker, no "Disable Movement" option. Camera, movement and clicks always reach the game; only a focused text box takes keys, and it lets go on Enter, Escape, a click or closing the menu.
- Window resizes from the bottom-right grip (`minSize` option, default 420x300); dragging is clamped to the screen. Columns scroll with the mouse wheel when content is taller than the window (accent scrollbar), and sections are clipped to the column instead of overlapping.
- Keybind indicator and watermark are dragged into place instead of X/Y sliders.
- Discord buttons, Credits section and the `getgenv().Config` / `luaguardvars` requirement removed.
- Save Config also stores the current theme (preset + colours); configs are per account: Settings > Config has Save for Me (`user-<name>`), Save as Global, and Use Global (delete mine). An account with no config of its own loads the global one (`autoload.txt`), 1 s after CreateSettingsTab (set `library.noAutoload = true` to skip). Theme section sits above Config on the right.
- Extra theme presets: Rose Pine, Rose Pine Moon, Ayu Dark, Ayu Mirage, Catppuccin Mocha, Dracula, Nord, Gruvbox, Tokyo Night, Kanagawa, Everforest, One Dark.
