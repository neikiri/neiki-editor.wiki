# 🔧 Toolbar Reference

> Complete reference for every toolbar button. Use button identifiers in the `toolbar` config array to build your layout.

---

## 🧭 How the Toolbar Config Works

```javascript
new NeikiEditor('#editor', {
    toolbar: [
        'bold', 'italic', '|',       // '|' = visual separator + wrapping group boundary
        'insertDropdown', '|',
        'moreMenu'
    ]
});
```

- Use `'|'` between groups for visual clarity
- Groups of buttons between separators wrap together as units on narrow screens
- Plugin buttons are referenced by their registered `name`
- Omit any button to exclude it from the toolbar

---

## ✍️ Text Formatting

Basic inline formatting commands.

| Identifier | Description | Shortcut |
|---|---|---|
| `bold` | Toggle bold (`<strong>`) | `Ctrl+B` |
| `italic` | Toggle italic (`<em>`) | `Ctrl+I` |
| `underline` | Toggle underline (`<u>`) | `Ctrl+U` |
| `strikethrough` | Toggle strikethrough (`<s>`) | — |
| `subscript` | Toggle subscript (`<sub>`) | — |
| `superscript` | Toggle superscript (`<sup>`) | — |
| `code` | Toggle inline `<code>` or `<pre><code>` block | — |
| `formatPainter` | Copy the selected text's inline formatting; select or click the target text to apply it once | — |
| `removeFormat` | Strip all formatting from selection | — |

> [!NOTE]
> When no text is selected, formatting commands auto-expand to the **word at the cursor**. You can bold a word by clicking inside it — no manual selection required.

---

## 🎨 Text Style

Dropdowns and pickers for typography and color.

| Identifier | Type | Description |
|---|---|---|
| `heading` | Select | Paragraph, H1–H6. Always defaults to "Paragraph" — never shows blank. |
| `fontSize` | Widget | Custom size widget: **[−]** / **[+]** buttons, text input, and preset dropdown (8–96px) |
| `lineHeight` | Editable numeric field | Apply a preset or custom line height from 0.1 to 10 to the current block or selection |
| `fontFamily` | Select | Sans Serif (Arial), Serif (Georgia), Monospace (Consolas), Cursive (Comic Sans MS) |
| `foreColor` | Color picker | Text color — preset palette, native color input, hex input |
| `backColor` | Color picker | Background highlight — same picker controls as `foreColor` |

### Font Size Widget

The `fontSize` item renders a custom interactive widget rather than a plain dropdown:

- **[−]** — decrease by 1px
- **Text input** — shows current size; type a custom value and press Enter
- **[+]** — increase by 1px
- **Dropdown** — click the input to choose from presets: 8, 9, 10, 11, 12, 14, 18, 24, 30, 36, 48, 60, 72, 96

> [!NOTE]
> The font size widget preserves your text selection when clicking +/− or choosing a preset.

### Color Picker Details

Both `foreColor` and `backColor` open a picker with:
- A grid of **preset web colors**
- A **Reset swatch** to remove the applied color
- A **native color input** (browser color dialog)
- A **hex input** — type any `#rrggbb` and press Enter or click Apply

The native color input and hex input stay in sync.

> [!TIP]
> On mobile, the color picker automatically adjusts its alignment to stay within the viewport.

---

## 📐 Alignment & Lists

| Identifier | Description |
|---|---|
| `alignLeft` | Align left |
| `alignCenter` | Center-align |
| `alignRight` | Align right |
| `alignJustify` | Justify (stretch to fill line width) |
| `bulletList` | Toggle unordered (bulleted) list |
| `numberedList` | Toggle ordered (numbered) list |
| `indent` | Increase indentation level |
| `outdent` | Decrease indentation level |

> [!NOTE]
> `Tab` and `Shift+Tab` also work for indent/outdent when the cursor is inside the editor.

---

## 🔗 Insert Dropdown

| Identifier | Description |
|---|---|
| `insertDropdown` | Opens a dropdown containing all insert actions (see below) |

The `insertDropdown` groups all insert-related actions into a single **Insert** button:

| Action | Description |
|---|---|
| **Link** | Insert or edit a hyperlink. Wraps selection or inserts at cursor. |
| **Image** | Insert image by URL, file upload, or drag & drop |
| **Video** | Insert video by URL or file upload |
| **Table** | Create a table (set rows, columns, optional header row) |
| **Emoji** | Open emoji picker grid |
| **Special Characters** | Open special characters picker grid |

### Individual Insert Buttons

These can also be added as standalone buttons:

| Identifier | Description |
|---|---|
| `blockquote` | Toggle blockquote on the current block |
| `horizontalRule` | Insert a horizontal rule (`<hr>`) |

### Image Dialog

The image insert dialog supports:
- **URL input** — paste any image URL
- **File picker** — select one or multiple files
- **Drag & drop** — drag files into the dialog's upload area

Without `imageUploadHandler`, files are embedded as base64. With the handler, files are uploaded and inserted as URLs.

### Video Dialog

- **URL input** — paste any video URL
- **File upload** — embeds as base64 or uploads via `videoUploadHandler`

Inserted videos render as `<video controls>` and can be resized/repositioned like images.

---

## 🛠️ Tools

| Identifier | Description | Shortcut |
|---|---|---|
| `undo` | Undo last action | `Ctrl+Z` |
| `redo` | Redo last undone action | `Ctrl+Y` / `Ctrl+Shift+Z` |
| `findReplace` | Open Find & Replace bar with regex support | — |
| `viewCode` | Toggle formatted HTML source view with syntax highlighting | — |

### Find & Replace Features

| Feature | Description |
|---|---|
| **Search field** | Type text to find |
| **Replace field** | Type replacement text |
| **Case Sensitive** | Toggle — when active, `Hello` ≠ `hello` |
| **Regex Mode** | Toggle — enables JS `RegExp` patterns |
| **Find Next** | Jump to next match (highlighted) |
| **Replace** | Replace current highlighted match |
| **Replace All** | Replace every occurrence at once |

**Useful regex patterns:**

| Pattern | Matches |
|---|---|
| `\b\w+\b` | Every word |
| `\d{4}` | 4-digit numbers |
| `https?://\S+` | URLs |
| `<em>.*?</em>` | Italic-wrapped text |

---

## ☀️ Theme Selector

Use `themeToggle` to render the built-in theme selector. The default toolbar puts it immediately before `moreMenu`, so a user can change the editor appearance without opening an overflow menu.

| Identifier | Type | Description |
|---|---|---|
| `themeToggle` | Select | Choose Light, Dark, Blue, Dark Blue, Midnight, Void, Autumn, Dracula, Catppuccin Latte, Catppuccin Frappé, Catppuccin Macchiato, or Catppuccin Mocha. The choice is persisted globally in `localStorage`. |

---

## ⋯ More Menu

The `moreMenu` button renders a **⋯** at the right edge of the toolbar. Its actions are grouped for a more balanced layout:

| Group | Item | Description |
|---|---|---|
| File | **Save** | Triggers the `onSave` callback (also: `Ctrl+S`) |
| File | **Preview** | Opens a preview modal with rendered content |
| File | **Download** | Downloads editor content as an `.html` file |
| File | **Print** | Opens the browser's print dialog |
| Editor | **Autosave** | Toggle autosave to `localStorage`; its aligned On/Off state shows the current setting |
| Editor | **Fullscreen** | Toggle fullscreen editing mode |
| Content | **Clear all** | Clear all content (styled red — destructive) |
| Help | **Help** | Show help modal (author, version, GitHub link) |

> [!TIP]
> You can hide the Help item with `showHelp: false` in config.

---

## 📝 Floating Toolbar

The floating toolbar appears automatically for desktop text selections. Configure its buttons with the `floatingToolbar` option, or set `floatingToolbar: false` to disable it entirely.

| Position | Buttons | Description |
|---|---|---|
| Left | ▲ ▼ | Move current block up / down |
| Right | **B** *I* <u>U</u> ~~S~~ 🔗 | Bold, Italic, Underline, Strikethrough, Insert Link |

Use `moveUp`, `moveDown`, `bold`, `italic`, `underline`, `strikethrough`, `link`, and `'|'` separators to define the layout. For example, removing `link` keeps links unavailable in the floating toolbar:

```javascript
floatingToolbar: ['moveUp', 'moveDown', '|', 'bold', 'italic', 'underline', 'strikethrough']
```

On touch-first devices, the floating toolbar stays hidden so it does not overlap the browser's native long-press selection controls. When an image is selected, the floating toolbar is replaced by the **image-specific toolbar** (Drag, Replace, Delete).

---

## 🏗️ Toolbar Examples

### Minimal — Writing-focused

```javascript
toolbar: [
    'bold', 'italic', 'underline', '|',
    'heading', '|',
    'bulletList', 'numberedList', '|',
    'insertDropdown', '|',
    'moreMenu'
]
```

### Standard — Balanced

```javascript
toolbar: [
    'undo', 'redo', '|',
    'bold', 'italic', 'underline', 'strikethrough', 'removeFormat', '|',
    'heading', 'fontSize', '|',
    'foreColor', 'backColor', '|',
    'alignLeft', 'alignCenter', 'alignRight', '|',
    'bulletList', 'numberedList', '|',
    'insertDropdown', '|',
    'moreMenu'
]
```

### Full-Featured (Default)

```javascript
toolbar: [
    'viewCode', 'undo', 'redo', 'findReplace', '|',
    'bold', 'italic', 'underline', 'strikethrough', 'superscript', 'subscript', 'code', 'removeFormat', '|',
    'heading', 'fontFamily', 'fontSize', 'lineHeight', '|',
    'foreColor', 'backColor', '|',
    'alignLeft', 'alignCenter', 'alignRight', 'alignJustify', '|',
    'indent', 'outdent', '|',
    'bulletList', 'numberedList', 'blockquote', 'horizontalRule', '|',
    'insertDropdown', '|',
    'themeToggle', 'moreMenu'
]
```

---

## 🔗 Related Pages

| | |
|---|---|
| [⚙️ Configuration](Configuration) | All config options |
| [🔌 Plugin API](Plugin-API) | Add custom toolbar buttons via plugins |
| [🧩 Advanced Features](Advanced-Features) | Detailed feature documentation |

---

<div align="center">
  <sub><a href="Home">← Back to Home</a></sub>
</div>
