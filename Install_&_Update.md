## 🚩 🏁 Auto Distro-Hyprland install scripts cloning and starting 🇵🇭

> [!CAUTION]
> If you are using FISH SHELL, DO NOT use this function. Clone and run `install.sh` instead

- NOTE: you need the `curl` package

```bash
sh <(curl -L https://raw.githubusercontent.com/LinuxBeginnings/Hyprland-Dots/main/Distro-Hyprland.sh)
```

- You can now use above command to automatically clone the Distro-Hyprland install scripts below
- It will clone the install scripts and start the `install.sh` 😎

> [!TIP]
> 🌐 KooL's Community Hyprland-Dots pull these Hyprland-Install Scripts below

- [Fedora-Linux](https://github.com/LinuxBeginnings/Fedora-Hyprland)

- [Arch-Linux](https://github.com/LinuxBeginnings/Arch-Hyprland)

- [OpenSUSE Tumbleweed](https://github.com/LinuxBeginnings/OpenSuse-Hyprland)

- [NixOS](https://github.com/LinuxBeginnings/NixOS-Hyprland) \* see note below for updating.

- [Debian Trixie, Testing, and SID Linux](https://github.com/LinuxBeginnings/Debian-Hyprland)

- [Ubuntu Linux](https://github.com/LinuxBeginnings/Ubuntu-Hyprland)

> [!NOTE]
> Ubuntu - Hyprland Project

- Just a small note regarding Ubuntu Hyprland Github Project.
- Separate Branches are arraigned per Ubuntu Versions.
  - I.e. Ubuntu branch 24.04 is for Ubuntu LTS 24.04
  - Currently ubuntu 24.04, 25.10 are supported
  - When 26.04 is released that will be supported
    - Then ubuntu 25.10 support will be dropped
    - Going forward only the LTS versions will be tested and supported
    - Interim releases _may_ work but won't be tested
- Refer to branches Readme for installations

> [!IMPORTANT]
> Ubuntu 24.04/25.10 installs now use a PPA to install the current version
> If this PPA in no longer available, support for Ubuntu will be dropped
> Unless a replacement PPA can be found.
> Ubuntu 26.04 currently has Hyprland v0.52.2 in their repository.
> Hopefully this gets updated and maintained going forward.
> If not, maybe the PPA maintainer will update his repo to support it.

<h3 align="left">
	<img src="https://github.com/LinuxBeginnings/Telegram-Animated-Emojis/blob/main/Flags/Chequered Flag.webp" alt="Sparkles" width="38" height="50" /> 
❗❗❗  
 To update to current Hyprland Dots, it is HIGHLY recommended to re-download the above Distro-Hyprland install scripts. This is because to ensure newest packages required for the changes are installed. The script is adjusted so you will get the latest Dots
❗❗❗
</h3>

> [!TIP]
> If you do not want to re-download Distro-Hyprland scripts above and use your old download Distro-Hyprland install scripts, you just need to update your old scripts with

```bash
git stash && git pull
```

### Updating your KooL Dots using the Distro-Hyprland scripts above

- after you run `install.sh` from the Distro-Hyprland scripts, you don't have to necessary select Y to all again (apart from KooL Hyprland Dots of course 😒). For things like Thunar, bluetooth, zsh, sddm etc, Since the updated packages are added and will be installed automatically.
- If you select N to KooL Hyprland Dots part, your Dots will not be updated.

## 🏴‍☠️🏴‍☠️🏴‍☠️🏴‍☠️ **_ DEBIAN and UBUNTU Hyprland Dots UPDATING NOTES _** 🏴‍☠️🏴‍☠️🏴‍☠️🏴‍☠️🏴‍☠️

> [!IMPORTANT]
> This is very Important for Debian and Ubuntu Dots
> A recent update to Debian-Hyprland, and Ubuntu-Hyprland 24.04 LTS and 25.10 allow them to run current Hyprland version.
> As of this writing, that's v0.53.3
> Debian builds from Source, Ubuntu from a PPA

### Ubuntu users make sure you pull from the correct branch when installing Hyprland!

- The installer will pull optionally pull the Hyprland config files and install them.

- Ubuntu 24.04

```bash
git clone --depth=1 https://github.com/LinuxBeginnings/Ubuntu-Hyprland.git -b 24.04  ~/Ubuntu-Hyprland
cd ~/Ubuntu-Hyprland
./install.sh
```

- Ubuntu 25.10

```bash
git clone --depth=1 https://github.com/LinuxBeginnings/Ubuntu-Hyprland.git -b 25.10  ~/Ubuntu-Hyprland
cd ~/Ubuntu-Hyprland
./install.sh
```

- Ubuntu 26.04 (BETA)
  - Use on spare system or VM!
  - When released the branch will be `-b 26.04`

```bash
git clone --depth=1 https://github.com/LinuxBeginnings/Ubuntu-Hyprland.git -b 26.04-development  ~/Ubuntu-Hyprland
cd ~/Ubuntu-Hyprland
./install.sh
```

- Debian Trixie or later only!

```bash
git clone --depth=1 https://github.com/LinuxBeginnings/Debian-Hyprland.git   ~/Debian-Hyprland
cd ~/Debian-Hyprland
./install.sh
```

To download the dotfiles only run:

```bash
git clone --depth=1 https://github.com/LinuxBeginnings/Hyprland-Dots  ~/Hyprland-Dots
cd ~/Hyprland-Dots
./copy.sh
```

- Note: `copy.sh` now has some options.
  - `copy --tty` will bypass the menu and run a simple text menu
  - `copy.sh --express-upgrade` will reduce the number of questions asked
    - You won't be prompted to restore old configs
    - It will auto trim the older backuped up configuration directories
    - It will not ask you to download wallpapers or set the SDDM background
  - They can be used in combination. `copy.sh --tty --express-upgrade`
  - `copy --help` for list of options

- For existing users of Ubuntu, or debian, you MUST RE-DOWNLOAD and RE-RUN the <distro>-Hyprland scripts. In order to get the updated version of Hyprland and support for the current dotfiles.

## 🔔 Automatic copy of dotfiles / configurations

> [!TIP]
> 🔣 Hyprland-Dots Related
> Below are for copying, and upgrading of KooL's dotfiles / configurations

> [!IMPORTANT]
> if you already have Hyprland-Dots directory, you can just cd into it and ran `git stash && git pull`

## Recommended upgrade method for Hyprland-Dots

- Go to the `Hyprland-Dots` directory. Which could be in your home directory or below the Hyprland installation dir.
- Run `git stash && git pull` This will download the current Hyprland Dotfiles
- Make sure the `copy.sh` script is executable. `chmod +x ./copy.sh`
- Run `./copy.sh` Follow the instructions to update to the latest version of the dotfiles.

## Cloning the dotfiles and using `copy.sh` to install the Hyprland config.

- This can be used on distros that already have Hyprland installed but may not have a Hyprland Package Installer. I.e. Gentoo

1.  Clone the Hyprland dotfiles repo by using git.
2.  Change directory `cd ~/Hyprland-Dots`
3.  Make `copy.sh` executable
4.  Run the `copy.sh` script

- Note: `copy.sh` now has some options.
  - `copy --tty` will bypass the menu and run a simple text menu
  - `copy.sh --express-upgrade` will reduce the number of questions asked
    - You won't be prompted to restore old configs
    - It will auto trim the older backuped up configuration directories
    - It will not ask you to download wallpapers or set the SDDM background
  - They can be used in combination. `copy.sh --tty --express-upgrade`
  - `copy --help` for list of options

- Please see the Important note above. Or better remove that directory first by typing in your terminal `rm rf Hyprland-Dots`

```bash
git clone --depth=1 https://github.com/LinuxBeginnings/Hyprland-Dots.git
cd Hyprland-Dots
```

- After cloning and CD into Hyprland-Dots

- to copy from main or upstream (recommended way)

```bash
chmod +x copy.sh
./copy.sh
```

> [!NOTE]
> In order for the script to correctly restore your waybar, before running copy.sh, you need to select first your waybar styles and configs. In that way, the symlinks will be updated.

### For NixOS ONLY

- To update your dots, you simply just add necessary packages in your `packages-fonts.nix` and then ran the `copy.sh` as per above.

#### 🗒️ Manual copy (not recommended for newbies) as I may have missed something

- Make sure you have the necessary packages as stated [HERE](https://github.com/LinuxBeginnings/Hyprland-Dots/wiki/Packages_Required)
- Backup your existing directories in ~/.config (advisable)
- copy all contents of configs into ~/.config, overwriting all
- copy contents of wallpapers into ~/Pictures/wallpapers/ (create wallpapers directory if required)
- make the Hyprland scripts executable

```bash
chmod +x $HOME/.config/hypr/scripts/*
chmod +x $HOME/.config/hypr/UserScripts/*
```

- Make sure to execute initial symlinks else some apps will fail to launch

```bash
ln -sf "$HOME/.config/waybar/configs/<any waybar config of choice>" "$HOME/.config/waybar/config"
ln -sf "$HOME/.config/waybar/style/<any waybar style of choice>" "$HOME/.config/waybar/style.css"
```

- NOTE: for the above commands, you should navigate in waybar configs & styles directories and choose layout and styles of choice. YOu can symlink any of the configs and styles of choice.

- after that initialize wallust with

```bash
wallust run path/wallpaper
```

- create a symlink for rofi themes into .local directory (necessary so rofi themes can be detected by Rofi-Theme-Selector)

```bash
ln -snf ~/.config/rofi/themes/* ~/.local/share/rofi/themes/
```

Log out and Re-log in

### 💔 Updating dots

> [!NOTE]
> Be sure to check the created the backup directories in ~/.config and delete as required. Hyprland-Dots v2.2 creates a backup whenever you ran either copy.sh or release.sh or even the distro-Hyprland install scripts. This is especially if you choose not to delete the backups when you are offered during running copy.sh

- at the moment, to update dots is to ran the automatic copy of dots (see above)
- after copy, log-out/log-in and then restore some settings from the created -backup directories in ~/.config/ .

> [!TIP]
> KooL's dots v2.3.8, it will offer to restore all the files in `~/.config/hypr/UserConfigs/` and `~/.config/hypr/UserScripts/` directory.

### 🎇 WARNING! on restoring the files in UserConfigs

- if you restore the files in UserConfigs directory, you have to manage the changes or updates from the Hyprland

### Development Branch

- If you want to see the what is upcoming or participate in enhancing the dots

```bash
git clone --depth=1 -b development https://github.com/LinuxBeginnings/Hyprland-Dots.git ~/Hyprland-Dots-development
cd Hyprland-Dots-development
chmod +× copy.sh
./copy.sh
```

- The development branch is use for PR, new features, etc, to test before pushing to main branch

> Note: The development branch changes quite often. If it NOT recommended for daily use
