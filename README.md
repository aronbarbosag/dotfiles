# Dotfiles - Configurações do VS Code

Este repositório contém minhas configurações pessoais do VS Code para sincronização com GitHub Codespaces.

## 📁 Conteúdo

- `settings.json` - Configurações gerais do VS Code
- `keybindings.json` - Atalhos de teclado personalizados
- `snippets/` - Snippets personalizados
  - `aron.code-snippets` - Snippets globais

## 🚀 Como usar no Codespaces

O GitHub Codespaces automaticamente aplica estas configurações quando você:

1. Cria este repositório com o nome `dotfiles`
2. O torna público ou privado (funciona em ambos)
3. Ativa nas configurações do Codespaces: [Settings > Codespaces](https://github.com/settings/codespaces)

## 💻 Instalação Manual (Local)

Para instalar estas configurações em uma nova máquina:

### Windows (PowerShell)

```powershell
# Fazer backup das configs atuais (opcional)
Copy-Item "$env:APPDATA\Code\User\settings.json" "$env:APPDATA\Code\User\settings.json.backup"
Copy-Item "$env:APPDATA\Code\User\keybindings.json" "$env:APPDATA\Code\User\keybindings.json.backup"
Copy-Item "$env:APPDATA\Code\User\snippets" "$env:APPDATA\Code\User\snippets.backup" -Recurse

# Copiar as novas configurações
Copy-Item "settings.json" "$env:APPDATA\Code\User\settings.json"
Copy-Item "keybindings.json" "$env:APPDATA\Code\User\keybindings.json"
Copy-Item "snippets\*" "$env:APPDATA\Code\User\snippets\" -Recurse -Force
```

### Linux/macOS

```bash
# Fazer backup das configs atuais (opcional)
cp ~/.config/Code/User/settings.json ~/.config/Code/User/settings.json.backup
cp ~/.config/Code/User/keybindings.json ~/.config/Code/User/keybindings.json.backup
cp -r ~/.config/Code/User/snippets ~/.config/Code/User/snippets.backup

# Copiar as novas configurações
cp settings.json ~/.config/Code/User/settings.json
cp keybindings.json ~/.config/Code/User/keybindings.json
cp -r snippets/* ~/.config/Code/User/snippets/
```

## 📝 Atualizar configurações

Quando fizer alterações locais e quiser atualizar o repositório:

```powershell
# Windows
Copy-Item "$env:APPDATA\Code\User\settings.json" "settings.json"
Copy-Item "$env:APPDATA\Code\User\keybindings.json" "keybindings.json"
Copy-Item "$env:APPDATA\Code\User\snippets\*" "snippets\" -Recurse -Force

git add .
git commit -m "Atualizar configurações"
git push
```

## ⚙️ Principais configurações incluídas

- Fonte: Source Code Pro
- Tema: Origamid Next
- Ícones: Ayu
- Formatador: Prettier (HTML, CSS, JS, TS, React)
- Python: Ruff + Pylance
- Snippets personalizados para React
- Configurações otimizadas para desenvolvimento

## 📦 Extensões recomendadas

Para instalar as mesmas extensões, veja a lista em `.vscode/extensions.json` (criar separadamente se necessário).

---

**Última atualização:** 09/03/2026
