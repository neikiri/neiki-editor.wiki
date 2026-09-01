# 📋 API Reference

> Complete reference for all public methods, properties, and callbacks on a `NeikiEditor` instance.

---

## 🏗️ Constructor

```javascript
const editor = new NeikiEditor(target, options);
```

| Parameter | Type | Description |
|---|---|---|
| `target` | `string \| HTMLElement` | CSS selector string or DOM element (`textarea`, `div`, etc.) |
| `options` | `object` | Optional configuration object — see [Configuration](Configuration) |

**Returns:** a `NeikiEditor` instance.

---

## 📄 Content Methods

### `getContent()` / `getHTML()`

Returns the current editor content as an HTML string.

```javascript
const html = editor.getContent();
// '<p>Hello <strong>world</strong></p>'
```

> [!NOTE]
> Both `getContent()` and `getHTML()` are aliases — they return identical results.

---

### `setContent(html)` / `setHTML(html)`

Replace the editor's content with the provided HTML string.

```javascript
editor.setContent('<p>New content here</p>');
```

---

### `getText()`

Returns the current content as plain text with all HTML tags stripped.

```javascript
const text = editor.getText();
// 'Hello world'
```

---

### `isEmpty()`

Returns `true` if the editor has no meaningful content.

```javascript
if (editor.isEmpty()) {
    alert('Please write something first!');
}
```

---

### `getJSON()`

Returns the editor content as a structured JSON object.

```javascript
const json = editor.getJSON();
```

---

### `setJSON(json)`

Set the editor content from a JSON object (previously obtained from `getJSON()`).

```javascript
editor.setJSON(savedJson);
```

---

### `insertHTML(html)`

Insert arbitrary HTML at the current cursor position.

```javascript
editor.insertHTML('<mark>highlighted text</mark>&nbsp;');
editor.insertHTML('<hr>');
```

---

### `clearAll()`

Remove all content from the editor.

```javascript
editor.clearAll();
```

---

## 🖊️ Selection Methods

### `getSelection()`

Returns the browser `Selection` object for the editor's content area.

```javascript
const selection = editor.getSelection();
```

---

### `wrapSelection(tag, attributes)`

Wrap the current selection in an HTML element.

```javascript
editor.wrapSelection('mark', { class: 'highlight' });
// <mark class="highlight">selected text</mark>
```

---

### `unwrapSelection(tag)`

Remove wrapping of the given tag from the current selection.

```javascript
editor.unwrapSelection('mark');
```

---

## ⚙️ Editor Control

### `focus()`

Programmatically focus the editor.

```javascript
editor.focus();
```

---

### `blur()`

Remove focus from the editor.

```javascript
editor.blur();
```

---

### `enable()`

Re-enable an editor that was previously disabled.

```javascript
editor.enable();
```

---

### `disable()`

Make the editor read-only. Content is visible but cannot be edited.

```javascript
editor.disable();
```

---

### `destroy()`

Remove the editor and restore the original `<textarea>` element. Cleans up all event listeners.

```javascript
editor.destroy();
```

> [!IMPORTANT]
> Always call `destroy()` when removing an editor from the DOM — especially in SPA frameworks (Vue, React). Failing to do so causes memory leaks.

---

### `toggleFullscreen()`

Toggle fullscreen editing mode on/off.

```javascript
editor.toggleFullscreen();
```

---

### `triggerSave()`

Programmatically trigger the `onSave` callback (same as `Ctrl+S`).

```javascript
editor.triggerSave();
```

---

### `previewContent()`

Open the preview modal showing the rendered content.

```javascript
editor.previewContent();
```

---

### `downloadContent()`

Download the current content as an `.html` file.

```javascript
editor.downloadContent();
```

---

### `createModal(content, options)` / `closeModal()`

Open or close a themed custom modal. `content` may be HTML or a DOM node; `options.className` adds a class to the modal wrapper. Buttons with `.neiki-modal-close` or `data-action="cancel"` close it automatically. The method returns the modal element so plugins can bind their own actions.

```javascript
const modal = editor.createModal(`
  <div class="neiki-modal-header">
    <h3>Insert block</h3>
    <button class="neiki-modal-close" type="button">×</button>
  </div>
  <div class="neiki-modal-body">Custom modal content</div>
`);

modal.querySelector('[data-action="insert"]')?.addEventListener('click', () => {
  editor.insertHTML('<p>Inserted by a plugin.</p>');
  editor.closeModal();
});
```

---

## Storage Cleanup Methods

### `clearAutosaveStorage()`

Remove the current editor's autosave state and saved autosave content from `localStorage`.

```javascript
editor.clearAutosaveStorage();
```

---

### `removeStorage(key)`

Remove one storage key from the current editor scope.

```javascript
editor.removeStorage('autosave_content');
```

---

### `removeStorageByPrefix(prefix)`

Remove all keys from the current editor scope that match a prefix. Returns the number of removed keys.

```javascript
const removed = editor.removeStorageByPrefix('autosave_');
```

---

## 🎨 Theme Methods

### `toggleTheme()`

Cycle to the next built-in or registered third-party theme.

```javascript
editor.toggleTheme();
```

---

### `setTheme(theme)`

Set a specific theme by name.

```javascript
editor.setTheme('dark');       // a built-in or registered third-party theme name
editor.setTheme('light');
editor.setTheme('blue');
editor.setTheme('dark-blue');
editor.setTheme('midnight');
editor.setTheme('void');
editor.setTheme('autumn');
```

> [!NOTE]
> The selected theme is persisted to `localStorage` and applies globally to all editor instances on the page.

### `NeikiEditor.registerTheme(theme)` / `NeikiEditor.getThemes()`

Since version 3.14.0, `registerTheme()` supports direct script-tag registration. For automatic package discovery, use `loadThemes(url)` or the `themesUrl` configuration. A theme requires a lowercase, hyphenated `name` and a picker `label`; optional `dark`, `cssUrl`, and inline `css` properties control styling. `getThemes()` returns built-in and registered metadata.

```javascript
NeikiEditor.registerTheme({ name: 'forest', label: 'Forest', dark: true, cssUrl: '/themes/forest.css' });
NeikiEditor.getThemes();
NeikiEditor.loadThemes('/themes/');
```

---

## ⚡ Command Execution

### `execCommand(command, value)`

Execute any `document.execCommand` command on the editor content.

```javascript
editor.execCommand('bold');
editor.execCommand('foreColor', '#ff0000');
editor.execCommand('fontSize', '5');
```

---

## 🔌 Static Plugin Methods

These are called on the `NeikiEditor` class, not on an instance.

### `NeikiEditor.registerPlugin(plugin)`

Register a plugin globally. Available to all editor instances.

```javascript
NeikiEditor.registerPlugin({
    name: 'my-plugin',
    icon: '<svg viewBox="0 0 24 24">...</svg>',
    tooltip: 'My Custom Action',
    action: function(editor) { /* button clicked */ },
    init: function(editor) { /* editor initialized */ }
});
```

See [Plugin API](Plugin-API) for full details.

---

### `NeikiEditor.getPlugins()`

Returns an array of all currently registered plugins.

```javascript
const plugins = NeikiEditor.getPlugins();
plugins.forEach(p => console.log(p.name));
```

---

## Static Storage Cleanup Methods

These are called on the `NeikiEditor` class and work with full `localStorage` keys.

### `NeikiEditor.removeStorageKey(key)`

Remove one exact `localStorage` key.

```javascript
NeikiEditor.removeStorageKey('neiki_autosave_article-42_autosave_content');
```

---

### `NeikiEditor.removeStorageByPrefix(prefix)`

Remove all `localStorage` keys that start with the provided prefix. Returns the number of removed keys.

```javascript
const removed = NeikiEditor.removeStorageByPrefix('neiki_autosave_');
```

---

### `NeikiEditor.clearAutosaveStorage(prefix)`

Remove autosave keys by prefix. Defaults to `neiki_autosave_`, which clears all Neiki autosave scopes on the current origin.

```javascript
NeikiEditor.clearAutosaveStorage();
NeikiEditor.clearAutosaveStorage('neiki_autosave_article-42_');
```

---

## 📡 Callbacks Reference

Callbacks are passed in the options object at initialization:

| Callback | Signature | Fired when |
|---|---|---|
| `onReady` | `(editor) => void` | Editor is fully initialized |
| `onChange` | `(htmlContent) => void` | Any content change occurs |
| `onSave` | `(htmlContent) => void` | `Ctrl+S` or More → Save |
| `onFocus` | `() => void` | Editor gains focus |
| `onBlur` | `() => void` | Editor loses focus |

### Example — All callbacks

```javascript
const editor = new NeikiEditor('#editor', {
    onReady: (editor) => {
        console.log('Editor ready:', editor);
    },

    onChange: (content) => {
        // Auto-save to backend with debounce
        debounce(() => {
            fetch('/api/draft', {
                method: 'POST',
                body: JSON.stringify({ content })
            });
        }, 2000)();
    },

    onSave: (content) => {
        fetch('/api/save', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ content })
        })
        .then(() => console.log('Saved!'));
    },

    onFocus: () => {
        document.title = '✏️ Editing...';
    },

    onBlur: () => {
        document.title = 'My App';
    }
});
```

---

## 🧩 Instance Properties

| Property | Description |
|---|---|
| `editor.contentArea` | The `contenteditable` DOM element |
| `editor.toolbar` | The toolbar DOM element |

These are useful in `init` plugins that need to add event listeners directly.

---

## 🗂️ Quick Reference Cheatsheet

```javascript
// --- Content ---
editor.getContent()            // → HTML string
editor.setContent('<p>Hi</p>') // set content
editor.getText()               // → plain text
editor.isEmpty()               // → boolean
editor.getJSON()               // → JSON object
editor.setJSON(json)           // set from JSON
editor.getHTML()               // alias for getContent()
editor.setHTML(html)           // alias for setContent()
editor.insertHTML('<b>x</b>')  // insert at cursor
editor.clearAll()              // clear all content

// --- Selection ---
editor.getSelection()          // → Selection object
editor.wrapSelection('mark', { class: 'hl' })
editor.unwrapSelection('mark')

// --- Control ---
editor.focus()
editor.blur()
editor.enable()
editor.disable()
editor.destroy()               // remove editor, restore textarea
editor.toggleFullscreen()
editor.triggerSave()           // trigger onSave
editor.previewContent()        // open preview modal
editor.downloadContent()       // download as HTML file
editor.clearAutosaveStorage()  // clear current editor autosave
editor.removeStorage('autosave_content')
editor.removeStorageByPrefix('autosave_')

// --- Theme ---
editor.toggleTheme()           // cycle themes
editor.setTheme('dark')        // set specific theme

// --- Command ---
editor.execCommand('bold')

// --- Static ---
NeikiEditor.registerPlugin({ name, icon, tooltip, action, init })
NeikiEditor.getPlugins()       // → array of plugins
NeikiEditor.removeStorageKey('neiki_autosave_article-42_autosave_content')
NeikiEditor.removeStorageByPrefix('neiki_autosave_')
NeikiEditor.clearAutosaveStorage()
```

---

## 🔗 Related Pages

| | |
|---|---|
| [⚙️ Configuration](Configuration) | All init options and callbacks |
| [🔌 Plugin API](Plugin-API) | Extend the editor with custom plugins |
| [🧩 Advanced Features](Advanced-Features) | Deep dives into specific features |

---

<div align="center">
  <sub><a href="Home">← Back to Home</a></sub>
</div>
