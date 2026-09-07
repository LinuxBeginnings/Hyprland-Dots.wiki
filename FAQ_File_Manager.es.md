## Preguntas frecuentes sobre administradores de archivos

> **Idiomas:** [English](./FAQ_File_Manager) | [Español](./FAQ_File_Manager.es)

Si experimenta un error con Neovim al abrir archivos a través de Thunar, es posible que deba ajustar la entrada de escritorio (*desktop entry*).

Edite el archivo `neovim.desktop` ubicado en `~/.local/share/applications` o `/usr/share/applications`:

```ini
Exec=kitty nvim %F
Terminal=false
```
