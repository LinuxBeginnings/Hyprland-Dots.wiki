## Personalización de Waybar

> **Idiomas:** [English](./Customizing_waybar) | [Español](./Customizing_waybar.es)

Esta guía explica cómo personalizar Waybar, enfocándose en la creación de sus propios temas y estilos.

## Estructura de Waybar

Los archivos de configuración de Waybar se encuentran en `~/.config/waybar`.

El directorio contiene:

- `configs/`: Configuraciones de diseño predefinidas.
- `styles/`: Estilos CSS predefinidos.
- `modules/`: Definiciones de widgets compartidos (ej. reloj, espacios de trabajo).
- `config` y `style.css`: Enlaces simbólicos a la configuración y el estilo actualmente activos.

## 1. Crear una configuración personalizada

Utilice su administrador de archivos para navegar al directorio `configs/`. Duplique un archivo de configuración existente (por ejemplo, `default_laptop_v3`) y cámbiele el nombre.

> [!TIP]
> Ponga un número como prefijo en el nombre de su configuración personalizada (ej. `01-mi-config`) para que aparezca en la parte superior de la lista de selección.

<img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Tutorials/Waybar/2.Waybar.png" />

## 2. Modificar módulos

Las configuraciones de Waybar se dividen en tres secciones principales: `modules-left`, `modules-center` y `modules-right`.

Para eliminar un widget, simplemente borre su entrada de la sección correspondiente. Por ejemplo, para eliminar el clima o el selector de temas de la izquierda:

**Antes:**
<img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Tutorials/Waybar/3.Left-Modules-b4.png" />

**Después:**
<img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Tutorials/Waybar/4.Left-Modules-after.png" />

## 3. Cambiar estilos de los módulos

También puede modificar cómo se comportan los módulos. Por ejemplo, puede cambiar de un icono de espacio de trabajo a un número de espacio de trabajo eliminando el identificador específico del módulo (por ejemplo, cambiando `hyprland/workspaces#kanji` a `hyprland/workspaces`).

**Antes:**
<img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Tutorials/Waybar/5.Center-Modules-b4.png" />

**Después:**
<img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Tutorials/Waybar/6.Center-Modules-after.png" />

## 4. Personalizar tamaños de fuente

Navegue al directorio `styles/` y duplique un estilo que le guste. Para aumentar el tamaño de la fuente, edite el archivo CSS y ajuste el porcentaje de la fuente.

**Antes:**
<img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Tutorials/Waybar/9.Font-size-b4.png" />

**Después:**
<img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Tutorials/Waybar/10.Font-size-after.png" />

## 5. Aplicar sus cambios

Una vez que haya guardado sus archivos, aplíquelos utilizando los siguientes atajos de teclado:

- `SUPER + ALT + B`: Seleccionar su **configuración** personalizada.
- `SUPER + CTRL + B`: Seleccionar su **estilo** personalizado.

<img align="center" width="100%" src="https://raw.githubusercontent.com/LinuxBeginnings/screenshots/main/Tutorials/Waybar/14.Waybar-after.png" />
