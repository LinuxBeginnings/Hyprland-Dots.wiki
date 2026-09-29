<!--toc:start-->
- [Notas para usuarios de GPU NVIDIA](#notas-para-usuarios-de-gpu-nvidia)
- [Tipos de controladores](#tipos-de-controladores)
- [Paquetes requeridos](#paquetes-requeridos)
- [Configuración de KMS / modprobe](#configuración-de-kms--modprobe)
- [Variables de entorno](#variables-de-entorno)
  - [Variables esenciales para Nvidia](#variables-esenciales-para-nvidia)
  - [VRR / G-Sync / Sincronización adaptativa](#vrr--g-sync--sincronización-adaptativa)
  - [Gráficos híbridos / Multi-GPU](#gráficos-híbridos--multi-gpu)
- [Problemas comunes](#problemas-comunes)
  - [Parpadeo en aplicaciones Electron / CEF](#parpadeo-en-aplicaciones-electron--cef)
  - [Parpadeo en juegos XWayland](#parpadeo-en-juegos-xwayland)
  - [Problemas de suspensión / reactivación](#problemas-de-suspensión--reactivación)
  - [Multimonitor con gráficos híbridos (Portátiles)](#multimonitor-con-gráficos-híbridos-portátiles)
  - [Aceleración de video por hardware VA-API](#aceleración-de-video-por-hardware-va-api)
- [Mejorar el rendimiento en tarjetas Nvidia antiguas (Controlador 470)](#mejorar-el-rendimiento-en-tarjetas-nvidia-antiguas-controlador-470)
<!--toc:end-->

## Notas para usuarios de GPU NVIDIA

> **Idiomas:** [English](./FAQ_NVIDIA) | [Español](./FAQ_NVIDIA.es)

> [!NOTE]
> No existe soporte *oficial* de Hyprland para hardware Nvidia. Estos son consejos recopilados por la comunidad.  
> Las variables de entorno se configuran en `~/.config/hypr/UserConfigs/user_env.lua` con `hl.env("CLAVE", "VALOR")`.  
> Wiki oficial de Hyprland para Nvidia: [wiki.hyprland.org/Nvidia](https://wiki.hyprland.org/Nvidia/)

## Tipos de controladores

Hay tres configuraciones que puede utilizar con controladores Nvidia:

1. **Controladores propietarios** — `nvidia-dkms` (recomendado para la mayoría de usuarios)
2. **Controladores propietarios + módulos abiertos del kernel** — `nvidia-open-dkms`
3. **Nouveau** — controlador de código abierto, para tarjetas antiguas o sin soporte

> [!WARNING]
> Para la **serie Nvidia 50xx** (5090, 5080, etc.) o más nuevas, los **módulos de kernel abiertos son OBLIGATORIOS**.  
> Utilice `nvidia-open-dkms` en lugar de `nvidia-dkms`.

Según Nvidia, los módulos abiertos también son recomendados para arquitecturas **Turing y Ampere** (series 16xx, 20xx y posteriores). Pruebe ambos si su tarjeta los admite.

## Paquetes requeridos

Asegúrese de tener instalados:

- `nvidia-utils` — controladores gráficos de espacio de usuario (requerido)
  - Instale también `lib32-nvidia-utils` si utiliza Steam, Wine u otros paquetes de 32 bits / juegos
- `egl-wayland` — necesario para compatibilidad EGL + Wayland
  - En Ubuntu: `libnvidia-egl-wayland1` y `libnvidia-egl-gbm1`

## Configuración de KMS / modprobe

Debe habilitar `modeset` para el módulo DRM de Nvidia y opcionalmente cargar los módulos al inicio del arranque (Early KMS).

Consulte la wiki oficial para ver las instrucciones completas: [Nvidia — Early KMS, modeset and fbdev](https://wiki.hyprland.org/Nvidia/#early-kms-modeset-and-fbdev)

## Variables de entorno

Edite `~/.config/hypr/UserConfigs/user_env.lua`. Habilite/deshabilite variables **de una en una** y reinicie entre cambios — algunas combinaciones pueden impedir que Hyprland inicie.

> [!CAUTION]
> Si Hyprland no inicia tras un cambio, presione `CTRL + ALT + F2` (o F3) para ingresar en TTY y revertir el cambio. Pruebe escribiendo `Hyprland` en TTY.

### Variables esenciales para Nvidia

```lua
hl.env("LIBVA_DRIVER_NAME", "nvidia")            -- Habilitar aceleración por hardware Nvidia
hl.env("__GLX_VENDOR_LIBRARY_NAME", "nvidia")
hl.env("GBM_BACKEND", "nvidia-drm")              -- Forzar backend GBM
```

### VRR / G-Sync / Sincronización adaptativa

```lua
hl.env("__GL_GSYNC_ALLOWED", "1")                -- Permitir G-Sync en monitores compatibles
hl.env("__GL_VRR_ALLOWED", "0")                  -- Sincronización adaptativa — poner en 0 para evitar fallos en juegos
```

### Gráficos híbridos / Multi-GPU

```lua
-- Establecer GPU principal explícitamente (lista separada por dos puntos, primera = principal)
hl.env("AQ_DRM_DEVICES", "/dev/dri/card1:/dev/dri/card0")

-- Desactivar modificadores lineales forzados en buffers multi-GPU
hl.env("AQ_FORCE_LINEAR_BLIT", "0")

-- Desactivar sincronización explícita en buffers multi-GPU
hl.env("AQ_MGPU_NO_EXPLICIT", "1")

-- Usar interfaz DRM heredada en lugar de atomic mode setting — NO recomendado
-- hl.env("AQ_NO_ATOMIC", "1")
```

## Problemas comunes

### Parpadeo en aplicaciones Electron / CEF

Las aplicaciones Electron y CEF parpadean porque se ejecutan en XWayland por defecto. Para habilitar Wayland nativo:

```lua
hl.env("ELECTRON_OZONE_PLATFORM_HINT", "auto")
```

Esto funciona para Vesktop, VSCodium, Obsidian y la mayoría de aplicaciones Electron.

Para aplicaciones que requieren parámetros manuales, inicie con:

```
--enable-features=UseOzonePlatform --ozone-platform=wayland
```

Para **Spotify** en Arch, use `spotify-launcher` (repositorios oficiales) en lugar del paquete de AUR. Luego cree `~/.config/spotify-launcher.conf`:

```toml
[spotify]
extra_arguments = ["--enable-features=UseOzonePlatform", "--ozone-platform=wayland"]
```

En **NixOS**, configure `NIXOS_OZONE_WL=1` para configurar automáticamente todas las aplicaciones Electron/CEF para Wayland.

A partir de **Electron 35 / Chromium 134**, también puede agregar este flag para solucionar parpadeos mediante el protocolo syncobj:

```
--enable-features=WaylandLinuxDrmSyncobj
```

### Parpadeo en juegos XWayland

Los juegos en XWayland pueden parpadear o mostrar fotogramas desordenados debido a problemas de sincronización en el controlador Nvidia.

**Solución:** Asegúrese de tener:

- `xorg-xwayland` ≥ 24.1
- `wayland-protocols` ≥ 1.34
- Controlador Nvidia ≥ 555

Estos componentes habilitan la sincronización explícita (*explicit sync*) y resuelven el parpadeo.

Si su GPU ya no es compatible con el controlador 555+, instale la **serie 535xx**:

- [Paquetes AUR de 535xx (Arch)](https://aur.archlinux.org/packages?O=0&K=535xx)

### Problemas de suspensión / reactivación

> [!NOTE]
> En Arch Linux y NixOS, los pasos siguientes ya están configurados automáticamente.

Habilite los servicios de administración de energía de Nvidia:

```bash
sudo systemctl enable nvidia-suspend.service
sudo systemctl enable nvidia-hibernate.service
sudo systemctl enable nvidia-resume.service
```

Agregue esto a los parámetros del kernel:

```
nvidia.NVreg_PreserveVideoMemoryAllocations=1
```

Para **NixOS**:

```nix
hardware.nvidia.powerManagement.enable = true;
```

> [!WARNING]
> Si utiliza los controladores abiertos de Nvidia y continúa teniendo problemas de suspensión, pruebe cambiar a los controladores totalmente propietarios.

### Multimonitor con gráficos híbridos (Portátiles)

Si tiene problemas de multimonitor en un portátil con Intel iGPU + Nvidia dGPU:

1. Desinstale `optimus-manager` si está instalado (deshabilitar el servicio no es suficiente — desinstálelo completamente).
2. Cambie en la BIOS del modo **gráficos híbridos** al modo **gráficos dedicados (discrete graphics)**.

Para configuraciones Multi-GPU donde los monitores conectados a Nvidia no responden:

1. Cambie la GPU primaria mediante `AQ_DRM_DEVICES` (ver variables arriba).
2. Establezca `AQ_FORCE_LINEAR_BLIT=0`.

### Aceleración de video por hardware VA-API

La aceleración de video por hardware en Nvidia + Wayland es posible mediante [nvidia-vaapi-driver](https://github.com/elFarto/nvidia-vaapi-driver).

**Instalación:**

```bash
# Arch
sudo pacman -S libva-nvidia-driver
```

**Luego agregue a sus variables de entorno:**

```lua
hl.env("NVD_BACKEND", "direct")
```

Firefox y Chromium requieren pasos adicionales — consulte el [README de nvidia-vaapi-driver](https://github.com/elFarto/nvidia-vaapi-driver).

## Mejorar el rendimiento en tarjetas Nvidia antiguas (Controlador 470)

[`VER AQUÍ`](https://github.com/JakooLit/Hyprland-Dots/discussions/123#discussion-6035205)
