## Gestores de inicio de sesión (SDDM, GDM, etc.)

> **Idiomas:** [English](./FAQ_Login_Managers) | [Español](./FAQ_Login_Managers.es)

## Teclado virtual en SDDM Sequoia

Consulte las [instrucciones del autor](https://codeberg.org/minMelody/sddm-sequoia#on-screen-keyboard) si desea utilizar teclados virtuales en SDDM.

## Se instaló zsh pero no inicia Hyprland automáticamente tras iniciar sesión

Esto se deshabilitó (alrededor de mayo de 2024) debido a que algunos usuarios que utilizaban los scripts Distro-Hyprland junto con otros entornos de escritorio (GNOME o Plasma) notaron que Hyprland iniciaba incluso cuando intentaban ingresar a su otro entorno.

Para volver a habilitar el inicio automático, edite `~/.zprofile` y elimine el símbolo de comentario (`#`) de las primeras líneas.

## Después de instalar sobre GNOME o Plasma, inicia el entorno de escritorio en lugar de Hyprland

1. Desactive el inicio de sesión automático y cierre la sesión actual.
2. Elija **Hyprland** (NO Hyprland-uswm-managed) en GDM o SDDM.

Si no ve Hyprland como opción, es posible que no se haya instalado correctamente. Revise los registros de instalación en el directorio `Distro-Hyprland/install-logs` y vuelva a ejecutar `./install.sh`.

## Regresa al gestor de inicio de sesión tras intentar ingresar

Revise sus registros del sistema. Generalmente esto significa que Hyprland o los paquetes requeridos no se instalaron correctamente, o que está en una máquina virtual sin aceleración 3D habilitada.

Puede intentar iniciar Hyprland manualmente:

1. Presione `CTRL + ALT + F2` (o F3) e inicie sesión en la terminal TTY.
2. Escriba `Hyprland`.

Si el comando no se encuentra, revise el directorio `Distro-Hyprland/install-logs` para identificar qué paquetes fallaron durante la instalación.
