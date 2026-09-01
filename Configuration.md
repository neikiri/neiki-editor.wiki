# ⚙️ Configuration

> All configuration options for Neiki's Editor, with types, defaults, and examples.

---

## 📋 Basic Usage

```javascript
const editor = new NeikiEditor('#editor', {
    // options here
});
```

> [!NOTE]
> All options are **optional**. The editor works with zero configuration out of the box.

---

## 📊 Options Reference

| Option | Type | Default | Description |
|---|---|---|---|
| `placeholder` | `string` | `'Start typing...'` | Ghost text shown when the editor is empty |
| `minHeight` | `number` | `300` | Minimum editor height in pixels |
| `maxHeight` | `number\|null` | `null` | Maximum height in pixels; enables scroll when exceeded. When `null`, the toolbar uses `position: sticky`. |
| `autofocus` | `boolean` | `false` | Automatically focus the editor on initialization |
| `spellcheck` | `boolean` | `true` | Enable browser spellcheck |
| `readonly` | `boolean` | `false` | Make editor read-only (visible but not editable) |
| `theme` | `string` | `'light'` | Initial built-in theme: `'light'`, `'dark'`, `'blue'`, `'dark-blue'`, `'midnight'`, `'void'`, or `'autumn'`; any registered third-party theme name also works since version 3.14.0 |
| `themesUrl` | `string\|false` | `'themes/'` | Folder containing `index.json` for automatic third-party theme discovery since version 3.14.0; set to `false` to disable loading |
| `language` | `string` | `'en'` | UI language: `en`, `cs`, `zh`, `es`, `de`, `fr`, `pt`, `ja` |
| `contextMenu` | `boolean` | `true` | Enable the custom desktop right-click context menu. Touch input uses the browser's native menu for long-press text selection; set to `false` to use the native menu everywhere |
| `autosaveKey` | `string\|null` | `null` | Custom `localStorage` scope for autosave isolation |
| `baseUrl` | `string\|null` | `null` | Absolute base URL used to render relative links and media while preserving relative URLs in output |
| `toolbar` | `array` | *(default set)* | Array of toolbar button identifiers |
| `floatingToolbar` | `array\|false` | *(full set)* | Floating selection toolbar button configuration; set to `false` to disable it |
| `customClass` | `string\|null` | `null` | Custom content style class that replaces the default `neiki-content-default-style` class |
| `showHelp` | `boolean` | `true` | Show Help button in the More menu (⋯) |
| `imageUploadHandler` | `function\|null` | `null` | Async `(file) => Promise<url>` for server image uploads |
| `videoUploadHandler` | `function\|null` | `null` | Async `(file) => Promise<url>` for server video uploads |
| `viewCodeEditor` | `object\|function\|null` | `null` | Third-party source-editor adapter or `(container, initialValue, editor) => adapter` factory; adapters implement `getValue()` and `setValue(value)` |
| `translations` | `object` | `{}` | Custom/override translation strings |
| `onChange` | `function\|null` | `null` | Callback fired on every content change |
| `onSave` | `function\|null` | `null` | Callback fired on save (`Ctrl+S` or More → Save) |
| `onFocus` | `function\|null` | `null` | Callback fired when editor gains focus |
| `onBlur` | `function\|null` | `null` | Callback fired when editor loses focus |
| `onReady` | `function\|null` | `null` | Callback fired once the editor is fully initialized |

---

## 🔧 Option Details

### `placeholder`

Shown as ghost text when the editor is empty. Disappears when the user starts typing.

```javascript
new NeikiEditor('#editor', {
    placeholder: 'Write your article here...'
});
```

---

### `minHeight` / `maxHeight`

Control the vertical size of the editor:

```javascript
new NeikiEditor('#editor', {
    minHeight: 200,
    maxHeight: 600    // content scrolls after 600px
});
```

> [!TIP]
> With `maxHeight: null` (default), the editor grows with content and the toolbar becomes sticky — it stays visible while the user scrolls through long documents.

---

### `baseUrl`

Set an absolute deployment URL to render relative link and media URLs in the editor. The original relative `href` and `src` values are preserved in saved HTML and source mode.

```javascript
new NeikiEditor('#content', {
    baseUrl: 'https://www.example.com/'
});
// Saved content may use /images/demo.png, /videos/demo.mp4, and /page/article.html.
```

---

### `theme`

Set the initial color theme. The user can change themes at runtime via the More menu.

```javascript
new NeikiEditor('#editor', {
    theme: 'dark'   // 'light' | 'dark' | 'blue' | 'dark-blue' | 'midnight' | 'void' | 'autumn'
});
```

> [!IMPORTANT]
> If the user has previously toggled the theme, the persisted `localStorage` value overrides this config option. User preference is always respected. See [Themes & Styling](Themes-and-Styling) for details.

---

### `contextMenu`

Enable or disable the custom desktop right-click context menu in the content area (Undo, Redo, Cut, Copy, Paste, Paste as Plain Text, Select All, Remove Formatting). Touch input always retains the browser's native context menu so long-press text selection and editing controls work normally. When set to `false`, the browser's native context menu is used on every device.

```javascript
new NeikiEditor('#editor', {
    contextMenu: false
});
```

---

### `language`

Set the UI language. Affects all tooltips, modals, status bar text, and system messages.

```javascript
new NeikiEditor('#editor', {
    language: 'cs'   // Czech UI
});
```

**Available languages:**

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

> [!NOTE]
> Language must be set at initialization. Changing it at runtime requires re-initializing the editor.

---

### `autosaveKey`

By default, autosave is scoped to the page URL + editor identity. When your app edits different records at the same URL, use `autosaveKey` to isolate drafts:

```javascript
new NeikiEditor('#editor', {
    autosaveKey: 'article-42'
});
```

See [Advanced Features — Autosave](Advanced-Features#-autosave) for full details.

---

### `customClass`

Replaces the default content typography class while keeping the internal `neiki-content` class that the editor uses for behavior and layout:

```javascript
new NeikiEditor('#editor', {
    customClass: 'my-custom-content'
});
```

Renders as:

```html
<div class="neiki-content my-custom-content" contenteditable="true"></div>
```

Without `customClass`, the same element renders with `class="neiki-content neiki-content-default-style"`. Use `customClass` when your own CSS should control typography and element styling without inheriting Neiki's default content styles:

```css
.my-custom-content {
    font-family: 'Georgia', serif;
    font-size: 18px;
    line-height: 1.8;
}
```

> [!NOTE]
> The old name `custom_class` is still accepted for backward compatibility.

---

### `imageUploadHandler`

An async callback for uploading images to your server instead of embedding them as base64. Applies to file picker, drag & drop, and clipboard paste.

```javascript
new NeikiEditor('#editor', {
    imageUploadHandler: async (file) => {
        const formData = new FormData();
        formData.append('image', file);
        const res = await fetch('/api/upload', { method: 'POST', body: formData });
        const data = await res.json();
        return data.url;  // must return the final image URL
    }
});
```

> [!TIP]
> Using `imageUploadHandler` is strongly recommended for production. It prevents bloated base64 content and lets browsers cache images properly.

---

### `videoUploadHandler`

Same as `imageUploadHandler` but for videos. Without it, video files are embedded as base64.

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

---

### `viewCodeEditor`

Replace the built-in HTML source textarea with any third-party code editor. Provide either an adapter directly or a factory that receives the source-view container, initial formatted HTML, and Neiki editor instance. The adapter must implement `getValue()` and `setValue(value)`; `destroy()` is optional and is called during `editor.destroy()`.

```javascript
new NeikiEditor('#editor', {
    viewCodeEditor: function(container, initialValue) {
        const codeEditor = createEditor(container, {
            language: 'xml',
            value: initialValue
        });

        return {
            getValue: () => codeEditor.getValue(),
            setValue: value => codeEditor.setValue(value),
            destroy: () => codeEditor.destroy?.()
        };
    }
});
```

The source editor is initialized only after Neiki creates its source-view container. This avoids querying a `.neiki-code-view-editor` element before it exists.

---

### `translations`

Override or extend any built-in translation string. Keys you provide are merged with the built-in ones — you only need to supply what you want to change.

```javascript
new NeikiEditor('#editor', {
    language: 'en',
    translations: {
        'toolbar.bold': 'Make it bold',
        'placeholder': 'Start your story...'
    }
});
```

---

### Callbacks

All callbacks receive the editor instance or relevant data:

```javascript
new NeikiEditor('#editor', {
    onReady: function(editor) {
        console.log('Editor ready!', editor);
    },

    onChange: function(content) {
        // fires on every keystroke / change
        console.log('New content:', content);
    },

    onSave: function(content) {
        // fires on Ctrl+S or More → Save
        fetch('/api/save', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ content })
        });
    },

    onFocus: function() {
        document.title = '✏️ Editing...';
    },

    onBlur: function() {
        document.title = 'My Page';
    }
});
```

---

## 🏗️ Toolbar Configuration

Customize the toolbar by passing an array of button identifiers:

```javascript
new NeikiEditor('#editor', {
    toolbar: [
        'bold', 'italic', 'underline', '|',
        'heading', 'fontSize', '|',
        'bulletList', 'numberedList', '|',
        'insertDropdown', '|',
        'moreMenu'
    ]
});
```

- Use `'|'` as a separator between groups. Groups wrap as whole units on narrow screens.
- Plugin buttons are referenced by their registered `name`.

For the full list of available buttons, see the [Toolbar Reference](Toolbar-Reference).

### `floatingToolbar`

Configure the toolbar displayed for desktop text selections. It accepts `moveUp`, `moveDown`, `bold`, `italic`, `underline`, `strikethrough`, `link`, and `'|'` separators. Omit an item to hide it, or use `false` to disable the toolbar entirely:

```javascript
new NeikiEditor('#editor', {
    floatingToolbar: ['bold', 'italic', 'underline', 'strikethrough']
});
```

On touch-first devices, the editor does not show this toolbar because the browser's native long-press selection controls are used instead.

**Default toolbar** (all features):

```javascript
toolbar: [
    'viewCode', 'undo', 'redo', 'findReplace', '|',
    'bold', 'italic', 'underline', 'strikethrough', 'superscript', 'subscript', 'code', 'removeFormat', '|',
    'heading', 'fontFamily', 'fontSize', '|',
    'foreColor', 'backColor', '|',
    'alignLeft', 'alignCenter', 'alignRight', 'alignJustify', '|',
    'indent', 'outdent', '|',
    'bulletList', 'numberedList', 'blockquote', 'horizontalRule', '|',
    'insertDropdown', '|',
    'moreMenu'
]
```

---

## 🔗 Related Pages

| | |
|---|---|
| [🔧 Toolbar Reference](Toolbar-Reference) | All available toolbar button identifiers |
| [🔌 Plugin API](Plugin-API) | Add custom buttons via plugins |
| [🧩 Advanced Features](Advanced-Features) | Autosave, themes, i18n deep dives |
| [🎨 Themes & Styling](Themes-and-Styling) | CSS customization guide |

---

<div align="center">
  <sub><a href="Home">← Back to Home</a></sub>
</div>
