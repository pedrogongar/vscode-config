# vscode-config

Configuración personal de VSCode para el stack Vue 3 + TypeScript + TailwindCSS + Python.

## Contenido

| Archivo | Descripción |
|---|---|
| `settings.json` | Configuración del editor |
| `extensions.json` | Extensiones recomendadas |
| `eslint.config.js` | ESLint flat config para Vue 3 + TS + Tailwind |
| `.prettierrc` | Reglas de formato |
| `ruff.toml` | Linter y formateador Python |

## Instalación

### 1. Extensiones

Copiar `extensions.json` a la carpeta `.vscode/` del proyecto o del workspace.
VSCode detectará el archivo y ofrecerá instalar todas las extensiones automáticamente.

Alternativamente, instalar desde la paleta de comandos:
```
Extensions: Show Recommended Extensions
```

### 2. Settings

**En NixOS** — gestionado desde `home/vscode.nix` en el repo `nixos-config`.

**En otros sistemas** — copiar el contenido de `settings.json` a:
- Linux/macOS: `~/.config/Code/User/settings.json`
- Windows: `%APPDATA%\Code\User\settings.json`

### 3. ESLint y Prettier

Copiar `eslint.config.js` y `.prettierrc` a la raíz del proyecto e instalar dependencias:

```bash
npm install -D \
  eslint \
  eslint-plugin-vue \
  @typescript-eslint/eslint-plugin \
  @typescript-eslint/parser \
  vue-eslint-parser \
  eslint-plugin-tailwindcss \
  prettier
```

### 4. Ruff (Python)

Copiar `ruff.toml` a la raíz del proyecto Python e instalar Ruff:

```bash
pip install ruff
```

## Uso en proyectos de empresa

Si el proyecto tiene su propia configuración de ESLint/Prettier/Ruff, eliminar los archivos de este repo:

```bash
rm eslint.config.js .prettierrc ruff.toml
```

## Stack

- **Vue 3** — `eslint-plugin-vue` con reglas `vue3-recommended`
- **TypeScript** — `@typescript-eslint` con tipado estricto (`any` prohibido)
- **Tailwind** — `eslint-plugin-tailwindcss` con orden de clases como warning
- **Python** — Ruff con reglas E, F, I, W, UP
- **Formato** — Prettier (TS/Vue/CSS) + Ruff (Python), 120 cols, comillas dobles

## Licencia

MIT
