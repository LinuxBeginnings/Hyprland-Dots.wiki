## 👣 Known issues and possible fixes to be posted here

### Waybar- Cava

- When you have cava running in waybar, no tooltips on waybar
- cava only plays on 1 monitor

### 🌈 Cava error

<img align="center" width="50%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Errors/cava.png" />

- from time to somebody asked about cava error. Wallust colors are connected to cava colors. for colors change. It may not work on you.
- to fix it, you need to assign a fix colors instead. Edit ~/.config/cava/config
- assign the fix colors

```
gradient_color_1 = '#0a0702'
gradient_color_2 = '#925E30'
gradient_color_3 = '#907253'
gradient_color_4 = '#9D8B6E'
gradient_color_5 = '#cdc9c3'
gradient_color_6 = '#6F887C'
gradient_color_7 = '#9D8B6E'
gradient_color_8 = '#cdc9c3'
```

- edit as well `~/.config/hypr/scripts Refresh.sh and RefreshNoWaybar.sh` and comment or delete the cava part
- edit as well `~/.config/wallust/wallust.toml` . Under templates comment or delete the 2 cava lines
