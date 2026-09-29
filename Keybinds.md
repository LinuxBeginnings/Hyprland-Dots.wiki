## Keybindings

> **Languages:** [English](./Keybinds) | [Español](./Keybinds.es)

> [!TIP]
> KooL's Dots include a searchable keybinding function via Rofi. Press `SUPER + SHIFT + K` or right-click the **HINTS** Waybar button to search.

## Keybinds location

Configuration files are located at:

- `~/.config/hypr/configs/system_keybinds.lua` (Default)
- `~/.config/hypr/UserConfigs/user_keybinds.lua` (User-defined)

For more information on how to add or edit your own keybinds, please refer to the [KooL FAQ](./FAQ_KooL).

> [!NOTE]
> **Super Key** refers to the Windows Key (`$mainMod`).

### Launcher / App Shortcuts

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>D</kbd> | App launcher (Rofi drun, filebrowser, run, window) |
| <kbd>Super</kbd> + <kbd>Enter</kbd> | Terminal (`LaunchTerminal.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>Enter</kbd> | Dropdown terminal (`Dropterminal.sh kitty`) |
| <kbd>Super</kbd> + <kbd>E</kbd> | File manager (`LaunchFileManager.sh`) |
| <kbd>Super</kbd> + <kbd>B</kbd> | Default web browser (`xdg-open`) |
| <kbd>Super</kbd> + <kbd>C</kbd> | SSH session manager (`rofi-ssh-menu.sh`) |
| <kbd>Super</kbd> + <kbd>S</kbd> | Web search (`RofiSearch.sh`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>S</kbd> | Window switcher (`rofi -show window`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>V</kbd> | Clipboard manager (`ClipManager.sh`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>E</kbd> | Emoji menu (`RofiEmoji.sh`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>C</kbd> | Calculator (`RofiCalc.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>M</kbd> | Online music & radio (`RofiBeats.sh`) |
| <kbd>Super</kbd> + <kbd>H</kbd> | Help / cheat sheet (`KeyHints.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>K</kbd> | Search keybinds helper (`KeyBinds.sh`) |

</div>

### Appearance / Theme / Wallpaper / Zoom

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>T</kbd> | Global theme switcher using Wallust (`ThemeChanger.sh`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>R</kbd> | Rofi theme selector (`RofiThemeSelector.sh`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd> | Modified Rofi theme selector (`RofiThemeSelector-modified.sh`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>K</kbd> | Kitty theme selector (`Kitty_themes.sh`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>G</kbd> | Ghostty theme selector (`Ghostty_themes.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>O</kbd> | Change Oh-My-Zsh theme (`ZshChangeTheme.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>A</kbd> | Animations menu (`Animations.sh`) |
| <kbd>Super</kbd> + <kbd>W</kbd> | Select wallpaper (`WallpaperSelect.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>W</kbd> | Wallpaper effects (`WallpaperEffects.sh`) |
| <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>W</kbd> | Random wallpaper (`WallpaperRandom.sh`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>O</kbd> | Toggle active window opacity |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>O</kbd> | Toggle blur (`ChangeBlur.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>B</kbd> | Set static rainbow border (`RainbowBorders-low-cpu.sh --run-once`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>Scroll Down</kbd> | Zoom in desktop (`cursor:zoom_factor * 2.0`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>Scroll Up</kbd> | Zoom out desktop (`cursor:zoom_factor / 2.0`) |

</div>

### Panels / Menus / Waybar

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>A</kbd> | Desktop overview (`OverviewToggle.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>E</kbd> | Quick settings menu (`Kool_Quick_Settings.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>N</kbd> | Notification panel (`swaync-client -t -sw`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>B</kbd> | Toggle Waybar on/off (`pkill -SIGUSR1 waybar`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>B</kbd> | Waybar styles menu (`WaybarStyles.sh`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>B</kbd> | Waybar layout menu (`WaybarLayout.sh`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>R</kbd> | Refresh bar and menus (`Refresh.sh`) |

</div>

### Session / System Controls

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>Q</kbd> | Close active window (`killactive`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>Q</kbd> | Terminate active process (`KillActiveProcess.sh`) |
| <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>Del</kbd> | Exit Hyprland / logout menu (`Logout.sh`) |
| <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>L</kbd> | Lock screen (`LockScreen.sh`) |
| <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>P</kbd> | Power menu (`Wlogout.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>H</kbd> | Toggle mute/unmute for active window (`Toggle-Active-Window-Audio.sh`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>G</kbd> | Toggle game mode (`GameMode.sh`) |
| <kbd>Super</kbd> + <kbd>N</kbd> | Toggle night light (`Hyprsunset.sh toggle`) |

</div>

### Window State / Floating / Fullscreen

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>F</kbd> | Maximize window (`fullscreen 1`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>F</kbd> | Fullscreen (`fullscreen 0`) |
| <kbd>Super</kbd> + <kbd>Space</kbd> | Toggle floating current window (`togglefloating`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>Space</kbd> | Float all windows (`Float-all-Windows.sh`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>Space</kbd> | Float all windows same size (`float.all.samesize.lua`) |

</div>

### Layout Controls

#### Global Layout Selection

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>L</kbd> | Toggle layouts (`ChangeLayout.sh toggle`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>1</kbd> | Dwindle layout (`ChangeLayout.sh dwindle`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>2</kbd> | Master layout (`ChangeLayout.sh master`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>3</kbd> | Scrolling layout (`ChangeLayout.sh scrolling`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>4</kbd> | Monocle layout (`ChangeLayout.sh monocle`) |

</div>

#### Master Layout

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>I</kbd> | Add master (`layoutmsg addmaster`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>D</kbd> | Remove master (`layoutmsg removemaster`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>Enter</kbd> | Swap with master (`layoutmsg swapwithmaster`) |

</div>

#### Dwindle Layout

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>I</kbd> | Toggle split (`layoutmsg togglesplit`) |
| <kbd>Super</kbd> + <kbd>P</kbd> | Toggle pseudo (`pseudo`) |
| <kbd>Super</kbd> + <kbd>M</kbd> | Set split ratio 0.3 (`splitratio 0.3`) |

</div>

#### Scrolling Layout

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>.</kbd> | Move to right column (`layoutmsg move +col`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>,</kbd> | Move to left column (`layoutmsg move -col`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>,</kbd> | Swap columns left (`layoutmsg swapcol l`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>.</kbd> | Swap columns right (`layoutmsg swapcol r`) |
| <kbd>Super</kbd> + <kbd>R</kbd> | Cycle column width preset (`0.25`, `0.33`, `0.5`, `0.66`, `0.75`, `1.0`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>H</kbd> | Horizontal scroll direction right (`scrolling:direction right`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>V</kbd> | Vertical scroll direction down (`scrolling:direction down`) |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>S</kbd> | Toggle scrolling direction (Horizontal / Vertical) |

</div>

### Focus / Move / Resize / Swap

#### Focus

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>J</kbd> | Cycle next window (layout-aware via `LayoutKeybindDispatch.sh cycle-next`) |
| <kbd>Super</kbd> + <kbd>K</kbd> | Cycle previous window (layout-aware via `LayoutKeybindDispatch.sh cycle-prev`) |
| <kbd>Super</kbd> + <kbd>←/→/↑/↓</kbd> | Focus window by direction (layout-aware via `LayoutKeybindDispatch.sh focus-*`) |
| <kbd>Alt</kbd> + <kbd>Tab</kbd> | Cycle next window (`LuaCycleWindow.sh next` / `cyclenext`) |

</div>

#### Move Windows

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>←/→/↑/↓</kbd> | Move window by direction (`movewindow l/r/u/d`) |

</div>

#### Swap Windows

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>ALT</kbd> + <kbd>←/→/↑/↓</kbd> | Swap window by direction (`LuaSwapWindow.sh l/r/u/d`) |

</div>

#### Resize Windows

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>←</kbd> | Width -50 (`resizeactive -50 0`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>→</kbd> | Width +50 (`resizeactive 50 0`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>↑</kbd> | Height -50 (`resizeactive 0 -50`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>↓</kbd> | Height +50 (`resizeactive 0 50`) |

</div>

#### Mouse Drag Controls

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>Left Click Drag</kbd> (`mouse:272`) | Move window (`movewindow`) |
| <kbd>Super</kbd> + <kbd>Right Click Drag</kbd> (`mouse:273`) | Resize window (`resizewindow`) |

</div>

### Window Grouping

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>G</kbd> | Toggle window grouping (`togglegroup`) |
| <kbd>Super</kbd> + <kbd>Tab</kbd> | Cycle group window forward (`changegroupactive f`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>Tab</kbd> | Cycle group window back (`changegroupactive b`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>J</kbd> | Move left into group (`moveintogroup l`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>H</kbd> | Move active window out of group (`moveoutofgroup`) |

</div>

### Workspaces

#### Navigation

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>Tab</kbd> | Next workspace (`workspace e+1`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>Tab</kbd> | Previous workspace (`workspace e-1`) |
| <kbd>Super</kbd> + <kbd>Scroll Down</kbd> / <kbd>Super</kbd> + <kbd>.</kbd> | Next workspace (`workspace e+1`) |
| <kbd>Super</kbd> + <kbd>Scroll Up</kbd> / <kbd>Super</kbd> + <kbd>,</kbd> | Previous workspace (`workspace e-1`) |

</div>

#### Direct Workspace Jump

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>1..9</kbd>, <kbd>0</kbd> (`code:10..19`) | Go to workspaces `1..10` |

</div>

#### Move Active Window (Follow)

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>1..9</kbd>, <kbd>0</kbd> (`code:10..19`) | Move to workspaces `1..10` |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>[</kbd> | Move to previous workspace (`movetoworkspace -1`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>]</kbd> | Move to next workspace (`movetoworkspace +1`) |

</div>

#### Move Active Window (Silent)

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>1..9</kbd>, <kbd>0</kbd> (`code:10..19`) | Move silently to workspaces `1..10` (`movetoworkspacesilent 1..10`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>[</kbd> | Move silently to previous workspace (`movetoworkspacesilent -1`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>]</kbd> | Move silently to next workspace (`movetoworkspacesilent +1`) |

</div>

#### Special Workspace & Multi-Monitor

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>U</kbd> | Toggle special workspace (`togglespecialworkspace`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>U</kbd> | Move to special workspace (`movetoworkspace special`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>F9</kbd> | Move current workspace to left monitor (`movecurrentworkspacetomonitor l`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>F10</kbd> | Move current workspace to right monitor (`movecurrentworkspacetomonitor r`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>F11</kbd> | Move current workspace to upper monitor (`movecurrentworkspacetomonitor u`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>F12</kbd> | Move current workspace to lower monitor (`movecurrentworkspacetomonitor d`) |

</div>

### Overview / Hyprview

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>A</kbd> | Desktop overview (`OverviewToggle.sh`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>Tab</kbd> | Hyprview Toggle (`toggle-qs-hyprview.sh smartgrid`) |

</div>

### Screenshots

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Super</kbd> + <kbd>Print</kbd> | Screenshot now (`ScreenShot.sh --now`) |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>Print</kbd> | Screenshot area (`ScreenShot.sh --area`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>Print</kbd> | Screenshot in 5s (`ScreenShot.sh --in5`) |
| <kbd>Super</kbd> + <kbd>CTRL</kbd> + <kbd>Shift</kbd> + <kbd>Print</kbd> | Screenshot in 10s (`ScreenShot.sh --in10`) |
| <kbd>Alt</kbd> + <kbd>Print</kbd> | Screenshot active window (`ScreenShot.sh --active`) |
| <kbd>Alt</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> | Hyprshot region capture to `~/Pictures/Screenshots` |
| <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> | Screenshot via Swappy editor (`ScreenShot.sh --swappy`) |

</div>

### Media / Audio / Hardware Keys

#### Volume & Microphone

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>XF86AudioRaiseVolume</kbd> | Volume up (`Volume.sh --inc`) |
| <kbd>XF86AudioLowerVolume</kbd> | Volume down (`Volume.sh --dec`) |
| <kbd>Alt</kbd> + <kbd>XF86AudioRaiseVolume</kbd> | Precise volume up (`Volume.sh --inc-precise`) |
| <kbd>Alt</kbd> + <kbd>XF86AudioLowerVolume</kbd> | Precise volume down (`Volume.sh --dec-precise`) |
| <kbd>XF86AudioMute</kbd> | Toggle output mute (`Volume.sh --toggle`) |
| <kbd>XF86AudioMicMute</kbd> | Toggle microphone mute (`Volume.sh --toggle-mic`) |

</div>

#### Playback Controls

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>XF86AudioPlayPause</kbd> / <kbd>XF86AudioPlay</kbd> / <kbd>XF86AudioPause</kbd> | Play / pause (`MediaCtrl.sh --pause`) |
| <kbd>XF86AudioNext</kbd> | Next track (`MediaCtrl.sh --nxt`) |
| <kbd>XF86AudioPrev</kbd> | Previous track (`MediaCtrl.sh --prv`) |
| <kbd>XF86AudioStop</kbd> | Stop playback (`MediaCtrl.sh --stop`) |

</div>

#### Power & Device Keys

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>XF86Sleep</kbd> | Suspend (`systemctl suspend`) |
| <kbd>XF86Rfkill</kbd> | Airplane mode toggle (`AirplaneMode.sh`) |

</div>

### Keyboard Layout Switching

<div align="left">

| Keys | Action |
| :--- | :--- |
| <kbd>Left Alt</kbd> + <kbd>Left Shift</kbd> (`ALT_L + SHIFT_L`) | Switch keyboard layout globally (`KeyboardLayout.sh switch`) |
| <kbd>Left Shift</kbd> + <kbd>Left Alt</kbd> (`SHIFT_L + ALT_L`) | Switch keyboard layout per-window (`Tak0-Per-Window-Switch.sh`) |

</div>

---

- All multimedia keys and brightness controls should work out-of-the-box.
- Use `SUPER + SHIFT + E` to access the Quick Settings Menu and additional keybindings.

<div style="display: flex; justify-content: space-between; width: 100%;">
  <a href="https://github.com/LinuxBeginnings/Hyprland-Dots" style="text-align: left;">
    <kbd>Back to Main 🔙</kbd>
  </a>
  <a href="Home" style="text-align: right;">
    <kbd>Back to Home 🏠</kbd>
  </a>
</div>
