# 🔧 Toolbar Reference

Complete reference for all toolbar buttons available in Neiki Editor. Use the `toolbar` array in your config to pick and arrange buttons.

---

## 🧭 How Toolbar Config Works

```javascript
new NeikiEditor('#editor', {
    toolbar: [
        'bold', 'italic', '|',    // '|' = visual separator
        'link', 'image'
    ]
});
```

> [!TIP]
> You can include any combination of buttons in any order. Use `'|'` between groups for visual clarity.

---

## ✍️ Text Formatting

Basic text formatting commands.

| Button | Icon | Description | Shortcut |
|--------|------|-------------|----------|
| `bold` | **B** | Toggle bold | `Ctrl+B` |
| `italic` | *I* | Toggle italic | `Ctrl+I` |
| `underline` | <u>U</u> | Toggle underline | `Ctrl+U` |
| `strikethrough` | ~~S~~ | Toggle strikethrough | — |
| `subscript` | X₂ | Toggle subscript | — |
| `superscript` | X² | Toggle superscript | — |
| `removeFormat` | T̸ | Remove all formatting from selection | — |

> [!NOTE]
> Formatting commands apply to the current text selection. If no text is selected, the formatting will apply to text typed after the cursor position.

---

## 🎨 Text Style

Dropdowns and pickers for styling text.

| Button | Type | Description |
|--------|------|-------------|
| `heading` | Dropdown | Paragraph, H1, H2, H3, H4, H5, H6 |
| `fontSize` | Dropdown | 10px, 12px, 14px, 16px, 18px, 20px, 24px, 28px, 32px, 36px |
| `fontFamily` | Dropdown | Arial, Georgia, Courier New, Times New Roman, Verdana, and more |
| `foreColor` | Color Picker | Text color — includes palette + reset button |
| `backColor` | Color Picker | Background highlight color — includes palette + reset button |

### Color Picker Details

The color picker provides:
- **A grid of preset colors** covering standard web colors
- **A "Reset" option** to remove the applied color and return to default

> [!TIP]
> Click outside the color picker or select a color to close it. The picker is positioned relative to the toolbar button.

---

## 📐 Alignment & Lists

Control text alignment, lists, and indentation.

| Button | Description |
|--------|-------------|
| `alignLeft` | Align text to the left |
| `alignCenter` | Center-align text |
| `alignRight` | Align text to the right |
| `alignJustify` | Justify text (stretch to fill line width) |
| `bulletList` | Toggle unordered (bulleted) list |
| `numberedList` | Toggle ordered (numbered) list |
| `indent` | Increase indentation level |
| `outdent` | Decrease indentation level |

> [!NOTE]
> `Tab` and `Shift+Tab` keyboard shortcuts also work for indent/outdent when the cursor is inside the editor.

---

## ➕ Insert Elements

Insert rich content into the editor.

| Button | Description |
|--------|-------------|
| `link` | Insert or edit a hyperlink (opens a modal dialog) |
| `image` | Insert image via URL or file upload (opens a modal dialog) |
| `table` | Insert a table with custom rows, columns, and optional header |
| `blockquote` | Toggle block quote on the current block |
| `horizontalRule` | Insert a horizontal line (`<hr>`) |
| `emoji` | Open emoji picker (100+ emojis) |
| `specialChars` | Open special characters picker (©, ®, €, π, Ω, arrows, etc.) |

### Link Dialog

When inserting a link, the modal provides:
- **URL** field
- **Display text** (pre-filled with selected text if any)
- **Open in new tab** checkbox

### Image Dialog

The image modal offers two ways to add images:
- **URL input** — paste any image URL
- **File upload** — converts to base64 and embeds in content

> [!IMPORTANT]
> Uploaded images are embedded as **base64 data URIs** directly in the HTML content. For large images, consider hosting them on a server and using the URL option instead.

### Emoji & Special Characters

Both pickers open a grid popup positioned below the toolbar button. Click any character to insert it at the cursor position.

---

## 🛠️ Tools

Utility buttons for editor control.

| Button | Description | Shortcut |
|--------|-------------|----------|
| `undo` | Undo the last action | `Ctrl+Z` |
| `redo` | Redo the last undone action | `Ctrl+Y` / `Ctrl+Shift+Z` |
| `findReplace` | Open Find & Replace bar with regex support | — |
| `viewCode` | Toggle HTML source code view | — |
| `fullscreen` | Toggle fullscreen editing mode | — |
| `themeToggle` | Switch between Light and Dark theme | — |
| `autosave` | Toggle autosave to localStorage | — |
| `print` | Open browser print dialog for editor content | — |

### Find & Replace Features

| Feature | Description |
|---------|-------------|
| **Case Sensitive** | Toggle case-sensitive search |
| **Regex Mode** | Enable regular expression patterns |
| **Find Next** | Navigate through matches with visual highlighting |
| **Replace** | Replace the current match |
| **Replace All** | Replace all matches at once |

### Theme Toggle

The `themeToggle` button switches between Light ☀️ and Dark 🌙 themes. The selected theme **persists across page reloads** via `localStorage`.

> [!TIP]
> You can also toggle the theme programmatically: `editor.toggleTheme();`

### Autosave

> [!CAUTION]
> The `autosave` button is **not included** in the default toolbar. It's designed for development/testing. For production, use the `onChange` callback to save content to your backend.

When enabled, autosave stores content to `localStorage` every 5 seconds. Content is restored on page reload **only** if autosave was active.

---

## 📝 Floating Toolbar

In addition to the main toolbar, a **floating toolbar** appears when you select text in the editor. It provides quick access to:

- **Bold**
- **Italic**
- **Underline**
- **Strikethrough**
- **Insert Link**

The floating toolbar follows the selection and disappears when the selection is cleared.

> [!NOTE]
> The floating toolbar is always enabled and cannot be customized through config. It provides the most commonly used formatting options for quick access.

---

## 🏗️ Minimal Toolbar Example

For a clean, minimal editor:

```javascript
new NeikiEditor('#editor', {
    toolbar: [
        'bold', 'italic', 'underline', '|',
        'heading', '|',
        'bulletList', 'numberedList', '|',
        'link', 'image', '|',
        'undo', 'redo'
    ]
});
```

## 🔥 Full-Featured Toolbar Example

For a complete editing experience:

```javascript
new NeikiEditor('#editor', {
    toolbar: [
        'undo', 'redo', '|',
        'bold', 'italic', 'underline', 'strikethrough', '|',
        'heading', 'fontSize', 'fontFamily', '|',
        'foreColor', 'backColor', '|',
        'alignLeft', 'alignCenter', 'alignRight', 'alignJustify', '|',
        'bulletList', 'numberedList', '|',
        'indent', 'outdent', '|',
        'link', 'image', 'table', '|',
        'blockquote', 'viewCode', 'horizontalRule', '|',
        'subscript', 'superscript', 'removeFormat', '|',
        'findReplace', 'emoji', 'specialChars', '|',
        'fullscreen', 'themeToggle', 'autosave', 'print'
    ]
});
```

---

## 🔗 Related Pages

- **[⚙️ Configuration](Configuration)** — All config options
- **[🔌 Plugin API](Plugin-API)** — Add custom toolbar buttons via plugins
- **[🧩 Advanced Features](Advanced-Features)** — Detailed feature documentation

---

<div align="center">
  <sub><a href="Home">← Back to Home</a></sub>
</div>
