## FAQ For File Managers

If you are seeing a Neovim error when opening files via Thunar, you may need to adjust the desktop entry.

<p align="center">
    <img align="center" width="49%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Errors/error-nvim.png" /> 
</p>

Edit the `neovim.desktop` file located in either `~/.local/share/applications` or `/usr/share/applications`:

```ini
Exec=kitty nvim %F
Terminal=false
```
