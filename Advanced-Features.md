# 🧩 Advanced Features

> Deep dives into tables, images, video, floating toolbar, block reordering, autosave, Find & Replace, and more.

---

## 📊 Tables

### Inserting a Table

Click the **Insert → Table** button. A dialog lets you configure:
- **Rows** — number of rows
- **Columns** — number of columns
- **Header row** — optional first row as `<th>` elements

### Table Context Menu

Right-click any table cell to access:

| Action | Description |
|---|---|
| **Insert Row Above** | Add a row above the current cell |
| **Insert Row Below** | Add a row below the current cell |
| **Insert Column Left** | Add a column to the left |
| **Insert Column Right** | Add a column to the right |
| **Delete Row** | Remove the current row |
| **Delete Column** | Remove the current column |
| **Delete Table** | Remove the entire table |
| **Merge Cells** | Merge selected cells horizontally (`colspan`) |
| **Split Cell** | Split a previously merged cell back to individual cells |

> [!TIP]
> To select multiple cells for merging: click the first cell, hold `Shift`, click the last cell in the same row, then right-click → Merge Cells.

### Column Resize

Hover near the border between two columns — a vertical drag handle appears. Drag it to resize:

1. The table switches to `table-layout: fixed` during resize
2. Adjacent columns are resized proportionally
3. Minimum column width is 40px
4. Works on both `<td>` and `<th>` cells
5. The handle appears when the cursor is within 6px of a column border

### Table Styling

Tables are rendered with default styles from `neiki-editor.css`:
- Bordered cells with subtle grid lines
- Header row with distinct background color
- Responsive 100% width
- Compatible with all 12 built-in themes

---

## 🖼️ Images

Neiki's Editor supports five ways to insert images:

### 1. URL Input
Click **Insert → Image**, paste a URL. Inserted as a standard `<img>` tag.

### 2. File Upload (Single or Multiple)
The image dialog supports **multiple file selection**. All selected images are inserted sequentially.

- **Without `imageUploadHandler`:** images are read via `FileReader` and embedded as base64 data URIs
- **With `imageUploadHandler`:** each file is passed to your async handler, the returned URL is inserted as `<img src="...">`

```javascript
new NeikiEditor('#editor', {
    imageUploadHandler: async (file) => {
        const formData = new FormData();
        formData.append('image', file);
        const res = await fetch('/api/upload', { method: 'POST', body: formData });
        const data = await res.json();
        return data.url;
    }
});
```

> [!TIP]
> Using `imageUploadHandler` is strongly recommended for production — it prevents bloated base64 content and enables browser caching.

> [!CAUTION]
> Without `imageUploadHandler`, base64-encoded images significantly increase the HTML content size. For large images or production use, configure the upload handler.

### 3. Drag & Drop

Drag image files directly into the editor content area. The editor detects the drop, uploads or reads as base64, and inserts each image at the drop position.

### 4. Clipboard Paste

Copy an image to your clipboard (screenshot, right-click → Copy Image) and paste with `Ctrl+V`. Works with or without `imageUploadHandler`.

### 5. Resize Images

Click any image to select it. **Resize handles** appear on all four corners (NW, NE, SW, SE):
- Drag any handle to resize
- Aspect ratio is **always maintained**
- A live **size label** (e.g. `640 × 480`) appears below the image while resizing
- Minimum size: 30px wide
- Click outside to deselect

### Image Toolbar

When an image is selected, a contextual toolbar appears:

| Button | Description |
|---|---|
| ⠿ Drag handle | Click and drag to reposition the image |
| Edit | Open a pre-filled dialog to update the image URL, alt text, width, or file without reinserting it |
| Replace | Open file picker to swap the current image |
| Delete | Remove the selected image |

> [!NOTE]
> The floating text-formatting toolbar is automatically hidden when an image is selected — only image-specific actions are shown.

---

## 🎬 Videos

Insert videos via **Insert → Video**:
- **URL input** — paste any video URL
- **File upload** — converted to base64 or uploaded via `videoUploadHandler`
- **Drag & drop** — drag a video file into the editor

```javascript
new NeikiEditor('#editor', {
    videoUploadHandler: async (file) => {
        const formData = new FormData();
        formData.append('video', file);
        const response = await fetch('/api/upload-video', { method: 'POST', body: formData });
        const data = await response.json();
        return data.url;
    }
});
```

Inserted videos render as `<video controls>` elements. They can be resized and repositioned just like images. Select a video and use **Edit** in its contextual toolbar to update its URL, title, width, or file without reinserting it.

---

## 🎨 Themes

Twelve built-in themes:

| Theme | Key | Description |
|---|---|---|
| Light | `'light'` | Clean white background, dark text. Default. |
| Dark | `'dark'` | Dark background, light text. Easy on the eyes. |
| Blue | `'blue'` | Bright blue interface, white canvas. |
| Dark Blue | `'dark-blue'` | Deep blue interface, blue accents. |
| Midnight | `'midnight'` | Near-black background, purple-pink accents. |
| Void | `'void'` | Dark purple cyberpunk theme with neon-purple glow accents. |
| Autumn | `'autumn'` | Warm retro theme with a brown background and orange accents. |
| Dracula | `'dracula'` | The official [Dracula theme](https://draculatheme.com) palette — dark purple-blue background with pink, purple, green, and yellow accents. |
| Catppuccin Latte | `'catppuccin-latte'` | The official [Catppuccin](https://catppuccin.com) light flavor — pastel light palette with mauve accents. |
| Catppuccin Frappé | `'catppuccin-frappe'` | The official [Catppuccin](https://catppuccin.com) Frappé flavor — pastel dark palette on a slate blue background. |
| Catppuccin Macchiato | `'catppuccin-macchiato'` | The official [Catppuccin](https://catppuccin.com) Macchiato flavor — pastel dark palette on a deep indigo background. |
| Catppuccin Mocha | `'catppuccin-mocha'` | The official [Catppuccin](https://catppuccin.com) Mocha flavor — pastel dark palette on the darkest charcoal background. |

### Setting the Theme

**At initialization:**
```javascript
new NeikiEditor('#editor', { theme: 'dark' });
```

**Programmatically:**
```javascript
editor.setTheme('dark-blue');
editor.toggleTheme();   // cycle: light → dark → blue → dark-blue → midnight → void → autumn → dracula → catppuccin-latte → catppuccin-frappe → catppuccin-macchiato → catppuccin-mocha → light
```

**Via the More menu (⋯):** The Change theme select lets users pick any theme.

### Theme Persistence

> [!IMPORTANT]
> The selected theme is persisted to `localStorage` as a **global** setting. This means:
> - It applies to all editor instances on the page
> - It persists across page reloads
> - If the user selected dark mode, it remains dark even if you set `theme: 'light'` in config — **user preference always takes priority**

### Styling with Themes

The dark theme applies the CSS class `neiki-dark` to the editor container. Target it for custom dark-mode styles:

```css
.neiki-dark .my-custom-element {
    background: #1e1e1e;
    color: #e0e0e0;
}
```

---

## 🌍 Localization (i18n)

### Supported Languages

| Code | Language |
|---|---|
| `en` | English (default) |
| `cs` | Czech |
| `zh` | Chinese |
| `es` | Spanish |
| `de` | German |
| `fr` | French |
| `pt` | Portuguese |
| `ja` | Japanese |

### Setting the Language

```javascript
new NeikiEditor('#editor', {
    language: 'cs'
});
```

### What Gets Translated

- All toolbar button tooltips
- Modal dialog labels (Link, Image, Table, Find & Replace)
- Status bar texts (word count, character count, block type)
- Autosave status messages
- System messages and confirmations

### Custom Translations

Override any translation key via the `translations` option:

```javascript
new NeikiEditor('#editor', {
    language: 'en',
    translations: {
        'toolbar.bold': 'Make Bold',
        'placeholder': 'Start writing here...'
    }
});
```

> [!NOTE]
> The `language` option must be set at initialization. Changing it at runtime requires re-initializing the editor.

---

## 🔍 Find & Replace

Open via the `findReplace` toolbar button. It opens as a draggable, non-modal panel above the editor content, so you can reposition it and continue editing while searching. The panel uses viewport positioning and remains where you placed it while the page or editor content scrolls.

| Feature | Description |
|---|---|
| **Search field** | Type text to find |
| **Replace field** | Type replacement text |
| **Case Sensitive** | Toggle — when active, `Hello` ≠ `hello` |
| **Regex Mode** | Toggle — enables JS `RegExp` patterns |
| **Find Next** | Jump to and highlight the next match |
| **Replace** | Replace the current highlighted match |
| **Replace All** | Replace all occurrences at once |

### Regex Examples

| Pattern | Matches |
|---|---|
| `\b\w+\b` | Every word |
| `\d{4}` | 4-digit numbers |
| `https?://\S+` | URLs |
| `<em>.*?</em>` | Italic-wrapped text |

---

## 💾 Autosave

Autosave is accessible via the **More menu** (⋯).

### How It Works

1. User enables Autosave from the More menu
2. A badge shows the autosave status (✓ active, ✕ inactive)
3. Content is saved to `localStorage` on every change
4. The status bar shows "Autosaving..." / "Saved locally"
5. On next page load with autosave still enabled, content is **restored automatically**

Autosave storage is scoped to page URL + editor identity by default. For isolation across records on the same URL, use `autosaveKey`:

```javascript
new NeikiEditor('#editor', {
    autosaveKey: 'article-42'
});
```

### Cleaning Saved Data

Use the instance methods when you want to clear data for the current editor scope:

```javascript
editor.clearAutosaveStorage();              // removes autosave_enabled and autosave_content
editor.removeStorage('autosave_content');   // removes one scoped key
editor.removeStorageByPrefix('autosave_');  // removes scoped keys matching a prefix
```

Use the static methods when you need to clean up full `localStorage` keys directly, including older or orphaned autosave entries:

```javascript
NeikiEditor.removeStorageKey('neiki_autosave_article-42_autosave_content');
NeikiEditor.removeStorageByPrefix('neiki_autosave_');
NeikiEditor.clearAutosaveStorage();         // shortcut for the default autosave prefix
```

> [!CAUTION]
> Autosave is designed for **development and draft recovery**. For production, use `onSave` or `onChange` callbacks to save to your backend:
> ```javascript
> new NeikiEditor('#editor', {
>     onChange: debounce(function(content) {
>         fetch('/api/save', { method: 'POST', body: JSON.stringify({ content }) });
>     }, 2000)
> });
> ```

---

## ✏️ Floating Toolbar

A context-sensitive toolbar that appears automatically when text is selected.

| Position | Buttons | Description |
|---|---|---|
| Left | ▲ ▼ | Move current block up / down |
| Right | **B** *I* <u>U</u> ~~S~~ 🔗 | Bold, Italic, Underline, Strikethrough, Link |

- Appears above the selection, follows cursor
- Disappears when selection is cleared
- **Move Up / Down** reorders the entire top-level block containing the selection
- When an image is selected, the floating toolbar is replaced by the **image-specific toolbar**

> [!NOTE]
> Configure its buttons with `floatingToolbar`, or set `floatingToolbar: false` to disable it. On touch-first devices, the editor uses the browser's native long-press selection controls instead, so the floating toolbar remains hidden.

---

## 🔀 Block Drag & Drop Reordering

Hover over any content block to reveal a **grip handle** (⠿) in a dedicated left gutter:

1. Move cursor near any top-level block (paragraph, heading, table, image, list, blockquote)
2. A grip icon (⠿) appears in the left gutter without covering the editable text
3. Click and drag to a new position
4. A **ghost preview** follows the cursor
5. A **dashed placeholder** shows the target drop position
6. Release to drop

Undo/Redo records block moves. `onChange` fires after each move.

> [!TIP]
> You can also use the ▲ ▼ buttons in the floating toolbar for keyboard-friendly block reordering.

---

## 📐 Status Bar

The status bar sits at the bottom of the editor:

| Position | Content |
|---|---|
| Left | Word count and character count |
| Right | Autosave status (when enabled) and current block type (p, h1, h2, h3, etc.) |

Updates automatically as you type or move the cursor.

---

## 🖨️ Print

Click **More → Print** to print the editor content:

1. Opens a new browser window
2. Copies the editor's HTML content with basic print styling
3. Triggers the browser's native print dialog
4. Closes the print window after printing

The printed output includes only the content — no toolbar, status bar, or editor chrome.

---

## 🔗 Related Pages

| | |
|---|---|
| [⚙️ Configuration](Configuration) | All config options including `imageUploadHandler`, `autosaveKey` |
| [🎨 Themes & Styling](Themes-and-Styling) | CSS customization and theme details |
| [📋 API Reference](API-Reference) | `setTheme`, `toggleTheme`, `insertHTML` and all methods |
| [🔒 Security](Security) | Sanitization details |

---

<div align="center">
  <sub><a href="Home">← Back to Home</a></sub>
</div>
