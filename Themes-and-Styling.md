# 🎨 Themes & Styling

> How to use built-in and third-party themes, customize colors, and style editor content with CSS.

---

## 🎨 Built-in Themes

Neiki's Editor ships with seven themes:

| Theme | Identifier | Description |
|---|---|---|
| **Light** | `'light'` | White background, dark text. Default. |
| **Dark** | `'dark'` | Dark background, light text. |
| **Blue** | `'blue'` | Bright blue toolbar, white canvas. |
| **Dark Blue** | `'dark-blue'` | Deep blue toolbar, blue accents. |
| **Midnight** | `'midnight'` | Near-black background, purple-pink accents. |
| **Void** | `'void'` | Dark purple cyberpunk theme with neon-purple glow accents. |
| **Autumn** | `'autumn'` | Warm retro theme with a brown background and orange accents. |

---

## 📦 Third-Party Themes

Since version 3.14.0, themes are discovered from a central manifest. Copy a downloaded package folder beneath the editor's [themes](../themes) folder and add its metadata paths to `themes/index.json`. Each package is self-contained with `theme.json`, `theme.css`, `theme.js`, and `LICENSE`. The default central manifest loads automatically when an editor is created.

```json
{
    "themes": ["forest/theme.json"]
}
```

Use `themesUrl` to point to another manifest folder, or `themesUrl: false` to opt out. The theme picker automatically includes loaded themes, which also work with `setTheme()`, `toggleTheme()`, and the existing global `localStorage` preference.

### Authoring a theme

```javascript
{
    "name": "forest",
    "label": "Forest",
    "dark": true,
    "entry": "theme.js",
    "stylesheet": "theme.css",
    "version": "1.0.0",
    "license": "MIT"
}
```

Use `.neiki-editor.neiki-theme-forest`, `.neiki-modal-overlay.neiki-theme-forest`, and `.neiki-context-menu.neiki-theme-forest` in `theme.css` to set editor variables. `name` accepts lowercase letters, numbers, and hyphens; `label` is deliberately owned by the package rather than Neiki's built-in translations. `theme.js` may call `NeikiEditor.registerTheme()` for manual script-tag installs. Use `NeikiEditor.getThemes()` to inspect loaded themes or `NeikiEditor.loadThemes('/themes/')` to load another manifest.

## 🔧 Setting the Theme

### At initialization

```javascript
new NeikiEditor('#editor', {
    theme: 'dark'
});
```

### Programmatically

```javascript
// Set a specific theme
editor.setTheme('light');
editor.setTheme('dark');
editor.setTheme('blue');
editor.setTheme('dark-blue');
editor.setTheme('midnight');
editor.setTheme('void');
editor.setTheme('autumn');
// Any registered external theme works too
editor.setTheme('forest');

// Cycle through built-in and registered themes
editor.toggleTheme();
```

### Via the More menu

The default toolbar includes a **Change theme** select in the More menu (⋯) that lets users switch themes at runtime.

---

## 💾 Theme Persistence

> [!IMPORTANT]
> The selected theme is saved to `localStorage` as a **global** setting. This means:
>
> - It applies to **all editor instances** on the page
> - It **persists across page reloads**
> - If a user previously chose dark mode, `theme: 'light'` in config is ignored — **user preference always wins**
>
> This is intentional design. If you need to programmatically override the user's saved preference, call `editor.setTheme()` after initialization.

---

## 🖌️ CSS Class Structure

Understanding the DOM structure helps when writing custom styles:

```html
<!-- Editor container -->
<div class="neiki-editor">

    <!-- Toolbar -->
    <div class="neiki-toolbar">...</div>

    <!-- Content area -->
    <div class="neiki-content neiki-content-default-style" contenteditable="true">
        <!-- User content here -->
    </div>

    <!-- Status bar -->
    <div class="neiki-status-bar">...</div>

</div>
```

When the dark theme is active, `neiki-dark` is added to the container:

```html
<div class="neiki-editor neiki-dark">
```

---

## 🖊️ Custom Content Styles

Use `customClass` to replace the default content typography class with your own class:

```javascript
new NeikiEditor('#editor', {
    customClass: 'article-content'
});
```

With no custom class, the content area uses `neiki-content neiki-content-default-style`. With the example above, it uses `neiki-content article-content`, so your CSS can fully define paragraph, heading, list, quote, image, table, and code styles.

```css
/* Apply custom typography to the content area */
.article-content {
    font-family: 'Georgia', serif;
    font-size: 18px;
    line-height: 1.9;
    color: #1a1a1a;
}

/* Style headings */
.article-content h1 {
    font-size: 2em;
    border-bottom: 2px solid #e5e7eb;
    padding-bottom: 0.3em;
}

/* Style blockquotes */
.article-content blockquote {
    border-left: 4px solid #3b82f6;
    background: #eff6ff;
    padding: 1em 1.5em;
    margin: 1.5em 0;
    font-style: italic;
}
```

---

## 🌙 Dark Mode Integration

Target the `.neiki-dark` class to apply custom styles when the dark theme is active:

```css
/* Custom elements in dark mode */
.neiki-dark .my-custom-element {
    background: #1e1e1e;
    color: #e0e0e0;
    border-color: #374151;
}

/* Custom content styles in dark mode */
.neiki-dark .article-content {
    color: #e2e8f0;
}

.neiki-dark .article-content blockquote {
    background: #1e3a5f;
    border-color: #3b82f6;
}
```

---

## 🎯 Overriding Editor Styles

You can override built-in styles by targeting Neiki's CSS classes. Use specific selectors to avoid conflicts:

```css
/* Override toolbar background for Light theme */
.neiki-editor .neiki-toolbar {
    background: #f8fafc;
    border-bottom: 2px solid #3b82f6;
}

/* Override content area font */
.neiki-editor .neiki-content {
    font-family: 'Inter', sans-serif;
    font-size: 16px;
}

/* Style table cells in the default content style */
.neiki-editor .neiki-content-default-style table td,
.neiki-editor .neiki-content-default-style table th {
    padding: 10px 14px;
}

/* Style inline code in the default content style */
.neiki-editor .neiki-content-default-style code {
    background: #f1f5f9;
    color: #dc2626;
    border-radius: 3px;
    padding: 1px 5px;
    font-size: 0.9em;
}

/* Dark mode overrides */
.neiki-editor.neiki-dark .neiki-content-default-style code {
    background: #1e293b;
    color: #f87171;
}
```

---

## 🧩 Theming the `themeToggle` Toolbar Button

You can add a standalone theme toggle select to the toolbar:

```javascript
new NeikiEditor('#editor', {
    toolbar: [
        'bold', 'italic', '|',
        'themeToggle',   // standalone theme select
        '|',
        'moreMenu'
    ]
});
```

---

## 🔗 Related Pages

| | |
|---|---|
| [⚙️ Configuration](Configuration) | `theme`, `customClass`, and all config options |
| [📋 API Reference](API-Reference) | `setTheme()`, `toggleTheme()` |
| [🧩 Advanced Features](Advanced-Features) | Complete feature reference |

---

<div align="center">
  <sub><a href="Home">← Back to Home</a></sub>
</div>
