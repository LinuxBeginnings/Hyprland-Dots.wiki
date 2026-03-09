## Monitors and Display Configuration

### Adjusting Monitor Resolution, Refresh Rate, etc

You can manually edit `~/.config/hypr/monitors.conf` or use `nwg-displays`.  
Launch `nwg-displays` via the Rofi Menu (`SUPER + D`) or via the KooL Settings Menu (`SUPER + SHIFT + E`).

### Saving Monitor Profiles

After you have adjusted your monitors, you can copy the file `~/.config/hypr/monitors.conf` into `~/.config/hypr/Monitor_Profiles` and name it as you wish.  
Reload those profiles using the KooL Settings Menu (`SUPER + SHIFT + E`) and choose **Monitor Profiles**.

> [!TIP]
> Do NOT delete `~/.config/hypr/Monitor_Profiles/default.conf` so you can always revert to it.

### Font size and scaling

- `nwg-look` is a very good app. Use it to adjust your own preference.
- for qt-apps, use `qt5ct` and/or `qt6ct` and `Kvantum`
- HiDPI users, I suggest you do the following to have a better appearance.
- > adjust scaling according to your taste by editing `~/.config/hypr/monitors.conf` or use `nwg-displays`
- > adjust font size using nwg-look (GTK Settings)
- > You can tweak the fonts scaling in Font tab in nwg-look
- > Lastly, if desired, adjust waybar fonts sizes in `~/.config/waybar/styles/` . NOT the styles.css since that is only a symlink to the styles in waybar styles directory
- to adjust Kitty fonts, edit `~/.config/kitty/kitty.conf`.

### Closed-lid laptops may wake display after settings or wallpaper changes

See notes on Laptops.conf and LaptopDisplay.conf in `~/.config/hypr/UserConfigs/`  
One solution if you have an external monitor, mirror your laptop display to the external monitor :)  

### Laptop brightness control may need driver-specific tweaks

This might work for you especially if you have nvidia [`LINK`](https://github.com/jakoolit/Arch-Hyprland/issues/82#issuecomment-2129291707)  
or this might help ['Arch Wiki Backlight'](https://wiki.archlinux.org/title/Backlight)
