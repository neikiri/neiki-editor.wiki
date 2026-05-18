<div align="center">

# 🖊️ Neiki's Editor Wiki

**Lightweight WYSIWYG Rich Text Editor**
*Zero dependencies · 30+ tools · Light, Dark, Blue & Dark Blue themes*

[![Version](https://img.shields.io/badge/Version-3.0.1-2563EB?style=for-the-badge&logo=semantic-release&logoColor=white&labelColor=000F15&logoWidth=20)](https://github.com/neikiri/neiki-editor)
[![License](https://img.shields.io/badge/License-AGPLv3-2563EB?style=for-the-badge&logo=open-source-initiative&logoColor=white&labelColor=000F15&logoWidth=20)](https://github.com/neikiri/neiki-editor/blob/main/LICENSE)

</div>

---

## 👋 Welcome

Welcome to the official **Neiki's Editor** documentation wiki! Here you'll find everything you need to install, configure, extend, and integrate the editor into your projects.

> [!TIP]
> New to Neiki's Editor? Start with the **[Getting Started](Getting-Started)** guide — you'll have a working editor in under 2 minutes.

---

## 📖 Wiki Pages

| Page | Description |
|------|-------------|
| **[🚀 Getting Started](Getting-Started)** | Installation, CDN setup, and your first editor |
| **[⚙️ Configuration](Configuration)** | All configuration options explained in detail |
| **[🔧 Toolbar Reference](Toolbar-Reference)** | Complete list of 30+ toolbar buttons |
| **[🔌 Plugin API](Plugin-API)** | Build custom plugins and extend the editor |
| **[🔗 Integration Guide](Integration-Guide)** | PHP, Vue.js, React, and AJAX examples |
| **[🧩 Advanced Features](Advanced-Features)** | Tables, images, themes, find & replace, and more |

---

## ⚡ Quick Start

```html
<!-- 1. Include assets (always latest version) -->
<script src="https://cdn.neikiri.dev/neiki-editor/neiki-editor.min.js"></script>

<!-- 2. Create a textarea -->
<textarea id="editor"></textarea>

<!-- 3. Initialize -->
<script>
  const editor = new NeikiEditor('#editor');
</script>
```

> [!NOTE]
> That's it — **zero config** required. The editor replaces the `<textarea>` with a full-featured WYSIWYG editor automatically.

---

## 🌟 Key Features

<table>
<tr>
<td width="50%">

### ✍️ Rich Text Editing
- Bold, italic, underline, strikethrough
- Headings (H1–H6), font size, font family
- Text & background colors
- Subscript, superscript

</td>
<td width="50%">

### 📊 Advanced Content
- Table creation with context menu & column resize
- Image upload (URL, file, drag & drop) with resize handles
- Block drag & drop reordering with grip handles
- Emoji & special characters pickers
- Blockquotes, horizontal rules, lists

</td>
</tr>
<tr>
<td width="50%">

### 🎨 Themes & UI
- Light, Dark, Blue, and Dark Blue themes with toggle
- Localization (English, Czech)
- Floating toolbar on text selection (with move block buttons)
- Fullscreen editing mode
- Status bar (word count, block type)

</td>
<td width="50%">

### 🔌 Developer Friendly
- Zero dependencies
- Plugin API for custom extensions
- PHP integration helper included
- Vue.js & React compatible
- Save, Preview, Download, Print built-in

</td>
</tr>
</table>

---

## ⌨️ Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+B` | Bold |
| `Ctrl+I` | Italic |
| `Ctrl+U` | Underline |
| `Ctrl+K` | Insert Link |
| `Ctrl+S` | Save (triggers `onSave` callback) |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` / `Ctrl+Shift+Z` | Redo |
| `Tab` | Indent |
| `Shift+Tab` | Outdent |

---

## 🌐 Browser Support

| Browser | Support |
|---------|---------|
| Chrome | ✅ Latest |
| Firefox | ✅ Latest |
| Safari | ✅ Latest |
| Edge | ✅ Latest |
| Opera | ✅ Latest |

> [!IMPORTANT]
> Neiki's Editor relies on `contentEditable` and `document.execCommand`, which are supported in all modern browsers. Internet Explorer is **not** supported.

---

## 📁 Project Structure

```
neiki-editor/
├── dist/
│   ├── neiki-editor.min.js   # Minified editor + embedded CSS (recommended)
│   ├── neiki-editor.min.css  # Minified styles
│   ├── neiki-editor.js       # Editor core (unminified)
│   └── neiki-editor.css      # Editor styles (unminified)
├── demo/
│   └── index.html            # Interactive demo page
│   └── logo.png              # Demo logo
├── php/
│   └── neiki-editor.php      # PHP integration helper
├── logo.png
├── package.json
├── README.md
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── SECURITY.md
```

---

## 📄 License

Neiki's Editor is released under the **GNU AGPLv3 License**. See [LICENSE](https://github.com/neikiri/neiki-editor/blob/main/LICENSE) for details.

---

<div align="center">
  <sub>Made with ❤️ for the web community</sub>
</div>
