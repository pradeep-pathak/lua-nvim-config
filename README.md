# ⚡ My Neovim Setup

A fast, minimal, and fully plug-and-play Neovim configuration built for web + backend development.

No bloat. No nonsense. Just a clean setup that works.

---

## ✨ Features

* 🔥 Fast startup with `lazy.nvim`
* 🌈 Catppuccin theme
* 🌳 Treesitter syntax highlighting
* 🤖 LSP support (HTML, CSS, JS/TS, Tailwind, PHP, Go, Lua)
* ⚡ Autocomplete with `nvim-cmp`
* 🎯 Emmet support
* 🎨 Tailwind CSS IntelliSense
* 🔍 Telescope fuzzy finder
* 🌿 Git integration
* 📁 File explorer
* 📊 Dashboard on startup
* 💡 Insert mode navigation (yes, really. I refuse to go into normal mode just to press h once.)

---

## 📦 Requirements

Make sure these are installed:

### 🧠 Core

* Neovim **v0.9+**
* Git
* Node.js (required for LSPs like tsserver, tailwind, emmet)

### ⚡ Recommended (but optional, kinda)

* ripgrep (for Telescope live grep)
* a Nerd Font (for icons)

---

## 🚀 Installation (Plug & Play)

### 1. Backup existing config (optional but smart)

```bash
mv ~/.config/nvim ~/.config/nvim.backup
```

### 2. Clone this config

```bash
git clone https://github.com/pradeep-pathak/lua-nvim-config ~/.config/nvim
```

### 3. Open Neovim

```bash
nvim
```

That’s it.

---

## ⚙️ First Launch Setup

On first launch:

* Plugins will install automatically
* LSP servers will install via Mason

If needed, run:

```vim
:Mason
```

and ensure everything is installed.

---

## 🧪 Verify Setup

Open any file:

```bash
nvim test.html
```

You should have:

* Autocomplete working
* Tailwind suggestions
* Emmet expansion
* Syntax highlighting

---

## ⌨️ Keybindings

### General

| Key          | Action               |
| ------------ | -------------------- |
| `<leader>ff` | Find files           |
| `<leader>fg` | Live grep            |
| `<leader>e`  | Toggle file explorer |
| `<leader>q`  | Close buffer         |

### LSP

| Key          | Action           |
| ------------ | ---------------- |
| `gd`         | Go to definition |
| `K`          | Hover docs       |
| `<leader>ca` | Code actions     |
| `<leader>rn` | Rename           |

### Diagnostics

| Key          | Action              |
| ------------ | ------------------- |
| `<leader>df` | Show error          |
| `]d`         | Next diagnostic     |
| `[d`         | Previous diagnostic |

### Navigation

| Key                       | Action            |
| ------------------------- | ----------------- |
| `Ctrl + h` (insert)       | Move left         |
| `Ctrl + l` (insert)       | Move right        |
| `Ctrl + h/j/k/l` (normal) | Window navigation |

---

## 🎯 Supported Languages

* HTML / CSS
* JavaScript / TypeScript
* Tailwind CSS
* PHP
* Go
* Lua

---

## 🧠 Notes

* Tailwind IntelliSense works best inside a project with:

  * `tailwind.config.js`
  * or `package.json`

* Emmet works in:

  * HTML
  * CSS
  * JSX/TSX

---

## 🛠 Troubleshooting

### LSP not working?

```vim
:Mason
```

Install missing servers.

---

### Telescope live grep not working?

Install ripgrep:

```bash
sudo apt install ripgrep
```

---

### Icons not showing?

Install a Nerd Font and set it in your terminal.

---

## 🔥 Philosophy

* Minimal but powerful
* Fast > fancy
* Tools should adapt to you (not the other way around)

---

## 🧼 Reset Everything

If something breaks:

```bash
rm -rf ~/.local/share/nvim
rm -rf ~/.cache/nvim
```

Then reopen Neovim.

---

## 🧠 Final Thought

This config is designed to:

> get out of your way so you can get to work (code)

---

Enjoy 🚀

