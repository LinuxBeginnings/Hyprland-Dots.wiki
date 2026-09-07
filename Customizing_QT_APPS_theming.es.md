## Personalización de temas para aplicaciones QT

> **Idiomas:** [English](./Customizing_QT_APPS_theming) | [Español](./Customizing_QT_APPS_theming.es)

Esta guía explica cómo personalizar las aplicaciones QT cuando se ejecuta Hyprland junto a KDE/Plasma.

## Uso de temas de KDE/Plasma

Por defecto, las aplicaciones QT obtienen su estilo mediante `Kvantum-Manager` a través de `qt5ct` o `qt6ct`. Para usar los temas configurados en su entorno Plasma, actualice las variables de entorno en `~/.config/hypr/UserConfigs/ENVariables.conf`.

### 1. Actualizar el tema de la plataforma

Modifique las líneas `QT_QPA_PLATFORMTHEME`:

```ini
env = QT_QPA_PLATFORMTHEME,kde
#env = QT_QPA_PLATFORMTHEME,qt5ct
#env = QT_QPA_PLATFORMTHEME,qt6ct
```

### 2. Actualizar el contexto de escritorio

Configure las variables de entorno `XDG_CURRENT_DESKTOP` y `XDG_SESSION_DESKTOP`:

```ini
env = XDG_CURRENT_DESKTOP,kde
env = XDG_SESSION_DESKTOP,kde
```

### 3. Aplicar anulación de estilo (Opcional)

También puede establecer explícitamente el estilo:

```ini
env = QT_STYLE_OVERRIDE,Breeze
```

> [!NOTE]
> Reemplace `Breeze` con el nombre real de su tema preferido.

> [!TIP]
> También puede iniciar `Kvantum-Manager` directamente para cambiar los temas.
