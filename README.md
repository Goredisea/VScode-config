# VScode-config

Configuración personal de Visual Studio Code.

## Contenido

- `User/settings.json`
- `User/keybindings.json`
- `User/snippets/`
- `extensions/extensions.txt` (extensiones instaladas)

## Restaurar extensiones

```bash
while IFS= read -r ext; do [ -n "$ext" ] && code --install-extension "$ext"; done < extensions/extensions.txt
```

## Nota

Se excluyen directorios y archivos sensibles/volátiles (p. ej. `globalStorage`, `workspaceStorage`, `History`, bases de datos y logs).
