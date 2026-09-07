## Preguntas frecuentes sobre paquetes de terceros

> **Idiomas:** [English](./FAQ_Packages) | [Español](./FAQ_Packages.es)

## VS Code / VScodium no se ejecuta

Si VS Code o VScodium no se abre, intente iniciarlo con el parámetro `--disable-gpu`:

```bash
code --disable-gpu
```

Una vez abierto, deshabilite la aceleración por hardware de forma permanente:
1. Abra la paleta de comandos (`Ctrl + Shift + P`).
2. Busque "Preferences: Configure Runtime Arguments".
3. Agregue la línea: `"disable-hardware-acceleration": true`.
4. Reinicie VS Code / VScodium.
