## 3rd Party Packages FAQ

> **Languages:** [English](./FAQ_Packages) | [Español](./FAQ_Packages.es)

## VS Code / VScodium not launching

If VS Code or VScodium does not launch, try running it with the `--disable-gpu` flag:

```bash
code --disable-gpu
```

Once launched, disable hardware acceleration permanently:
1. Open the command palette (`Ctrl + Shift + P`).
2. Enter "Preferences: Configure Runtime Arguments".
3. Add the line: `"disable-hardware-acceleration": true`.
4. Restart VS Code / VScodium.
