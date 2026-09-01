<div align="center">

<img src="https://raw.githubusercontent.com/neikiri/neiki-editor/main/assets/logo.png" alt="Neiki's Editor" width="360">

</div>

<h1 align="center">Neiki's Editor Documentation</h1>

<p align="center">
  <img src="https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E" alt="JavaScript">
  <img src="https://img.shields.io/badge/php-%23777BB4.svg?style=for-the-badge&logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/css-%23663399.svg?style=for-the-badge&logo=css&logoColor=white" alt="CSS">
  <br>
  <img src="https://img.shields.io/badge/License-AGPL--3.0-2563EB?style=for-the-badge&logo=open-source-initiative&logoColor=white&labelColor=000F15&logoWidth=20" alt="License">
  <img src="https://img.shields.io/badge/Version-3.10.0-2563EB?style=for-the-badge&logo=semantic-release&logoColor=white&labelColor=000F15&logoWidth=20" alt="Version">
</p>

<p align="center">
  <b>Lightweight WYSIWYG Rich Text Editor</b><br>
  <i>Easy to integrate, fully customizable, zero dependencies.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Features-30%2B%20Tools-3b82f6?style=flat&labelColor=383C43" />
  <img src="https://img.shields.io/badge/Themes-Light%20%26%20Dark-8b5cf6?style=flat&labelColor=383C43" />
  <img src="https://img.shields.io/badge/Setup-Zero%20Config-22c55e?style=flat&labelColor=383C43" />
  <img src="https://img.shields.io/badge/Size-Lightweight-f97316?style=flat&labelColor=383C43" />
</p>

---

## 👋 Welcome

Welcome to the official **Neiki's Editor** documentation. This wiki covers everything from a 2-minute quick start to advanced plugin development, full API reference, and framework integrations.

> [!TIP]
> **New here?** Jump straight to [🚀 Getting Started](Getting-Started) — you'll have a working editor on your page in under 2 minutes.

---

## 📚 Documentation Pages

<table>
<tr>
<td width="50%">

### 🟦 Start Here
| | |
|---|---|
| [🚀 Getting Started](Getting-Started) | Install, initialize, first steps |
| [⚙️ Configuration](Configuration) | All options with examples |
| [🔧 Toolbar Reference](Toolbar-Reference) | Every toolbar button explained |

</td>
<td width="50%">

### 🟩 Build & Extend
| | |
|---|---|
| [🔌 Plugin API](Plugin-API) | Create custom toolbar extensions |
| [🔗 Integration Guide](Integration-Guide) | PHP, Vue, React, Laravel |
| [📋 API Reference](API-Reference) | All methods & callbacks |

</td>
</tr>
<tr>
<td width="50%">

### 🟨 Deep Dives
| | |
|---|---|
| [🧩 Advanced Features](Advanced-Features) | Tables, images, video, i18n |
| [🎨 Themes & Styling](Themes-and-Styling) | Theming, CSS customization |
| [🔒 Security](Security) | Sanitization, XSS protection |

</td>
<td width="50%">

### 🟥 Project
| | |
|---|---|
| [📋 Changelog](Changelog) | Version history & release notes |

</td>
</tr>
</table>

---

## ⚡ 30-Second Quick Start

```html
<!-- 1. Include (CSS auto-bundled) -->
<script src="https://cdn.neikiri.dev/neiki-editor/neiki-editor.min.js"></script>

<!-- 2. Add a textarea -->
<textarea id="editor"></textarea>

<!-- 3. Initialize -->
<script>
  const editor = new NeikiEditor('#editor');
</script>
```

> [!NOTE]
> Zero config required. The `<textarea>` is replaced by a full-featured WYSIWYG editor automatically.

---

## ✨ Feature Highlights

<table>
<tr>
<td width="50%">

### ✍️ Rich Text
- Bold, italic, underline, strikethrough
- Headings H1–H6, font size widget, font family
- Text & background color pickers (palette + hex)
- Subscript, superscript, inline code, code blocks
- Remove formatting

</td>
<td width="50%">

### 📊 Content Blocks
- Tables — context menu, column resize, merge/split cells
- Images — URL, file upload, drag & drop, clipboard paste, resize handles
- Video — URL or file upload with `videoUploadHandler`
- Block drag & drop reordering with grip handles
- Blockquotes, horizontal rules, lists

</td>
</tr>
<tr>
<td width="50%">

### 🎨 UI & Themes
- **12 built-in themes:** Light, Dark, Blue, Dark Blue, Midnight, Void, Autumn, Dracula, Catppuccin Latte, Catppuccin Frappé, Catppuccin Macchiato, Catppuccin Mocha
- Floating toolbar on text selection
- Fullscreen editing mode
- Status bar (word count, character count, block type)
- Autosave with `localStorage`

</td>
<td width="50%">

### 🔌 Developer
- **Zero dependencies** — single file drop-in
- Plugin API for custom toolbar buttons
- PHP integration helper with sanitization
- Vue 2/3 & React compatible
- 8 built-in UI languages (en, cs, zh, es, de, fr, pt, ja)

</td>
</tr>
</table>

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+B` | Bold |
| `Ctrl+I` | Italic |
| `Ctrl+U` | Underline |
| `Ctrl+K` | Insert Link |
| `Ctrl+S` | Save (triggers `onSave` callback) |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` / `Ctrl+Shift+Z` | Redo |
| `Tab` / `Shift+Tab` | Indent / Outdent |

---

## 🌐 Browser Support

| Browser | Supported |
|---|---|
| Chrome | ✅ Latest |
| Firefox | ✅ Latest |
| Safari | ✅ Latest |
| Edge | ✅ Latest |
| Opera | ✅ Latest |
| Internet Explorer | ❌ Not supported |

> [!IMPORTANT]
> Neiki's Editor uses `contentEditable` and standard DOM APIs. All modern browsers are supported. Internet Explorer is **not** supported.

---

## 📁 Project Structure

```
neiki-editor/
├── dist/
│   ├── neiki-editor.min.js     # ← Use this (minified, CSS bundled)
│   ├── neiki-editor.min.css
│   ├── neiki-editor.js
│   └── neiki-editor.css
├── demo/
│   └── index.html
├── php/
│   └── neiki-editor.php        # PHP integration helper
├── README.md
├── CHANGELOG.md
├── LICENSE
└── package.json
```

---

## 📄 License

Released under the **[GNU AGPLv3 License](https://github.com/neikiri/neiki-editor/blob/main/LICENSE)**.

---

<div align="center">
  <sub>Made with ❤️ · <a href="https://neikiri.dev/editor">Live Demo</a> · <a href="https://github.com/neikiri/neiki-editor">GitHub</a></sub>
</div>
