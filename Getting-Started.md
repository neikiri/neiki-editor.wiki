# 🚀 Getting Started

Get Neiki Editor up and running in your project in under 2 minutes.

---

## 📦 Installation

### Option 1: CDN (Recommended)

Just one file — CSS is embedded automatically:

```html
<script src="https://cdn.jsdelivr.net/gh/neikiri/neiki-editor@2.6.0/dist/neiki-editor.min.js"></script>
```

Or if you prefer loading CSS separately:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/neikiri/neiki-editor@2.6.0/dist/neiki-editor.css">
<script src="https://cdn.jsdelivr.net/gh/neikiri/neiki-editor@2.6.0/dist/neiki-editor.js"></script>
```

> [!TIP]
> Using jsDelivr CDN gives you automatic global CDN caching and high availability.

### Option 2: Self-Hosted

Download `neiki-editor.min.js` (includes CSS) or `neiki-editor.js` + `neiki-editor.css` separately from the `dist/` folder:

```html
<!-- Single file (recommended) -->
<script src="/assets/neiki-editor.min.js"></script>

<!-- Or separate files -->
<link rel="stylesheet" href="/assets/neiki-editor.css">
<script src="/assets/neiki-editor.js"></script>
```

### Option 3: PHP Helper

If you're using PHP, the included helper class makes integration even easier:

```php
<?php require_once 'php/neiki-editor.php'; ?>
<head>
    <?= NeikiEditor::assets() ?>
</head>
```

> [!NOTE]
> The PHP helper outputs both CSS and JS tags automatically and prevents duplicate includes. See the **[Integration Guide](Integration-Guide)** for full details.

---

## ⚡ Quick Start

### Step 1 — Add a `<textarea>`

```html
<textarea id="my-editor">
    <p>Hello, world!</p>
</textarea>
```

### Step 2 — Initialize the editor

```html
<script>
    const editor = new NeikiEditor('#my-editor');
</script>
```

That's it! The editor replaces the `<textarea>` with a fully functional WYSIWYG editor. Any existing content inside the textarea will be loaded automatically.

---

## 🧪 Complete Example

Here's a full working HTML page:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Neiki Editor Demo</title>
    <script src="https://cdn.jsdelivr.net/gh/neikiri/neiki-editor@2.6.0/dist/neiki-editor.min.js"></script>
</head>
<body>
    <h1>My Editor</h1>
    <textarea id="editor">
        <p>Start writing something amazing...</p>
    </textarea>

    <script>
        const editor = new NeikiEditor('#editor', {
            placeholder: 'Type here...',
            minHeight: 400,
            theme: 'light',
            onChange: function(content) {
                console.log('Content changed!');
            }
        });
    </script>
</body>
</html>
```

> [!IMPORTANT]
> Always include the CSS file **before** the JS file. The editor needs styles to render correctly on initialization.

---

## 🎯 Initialization Targets

You can initialize the editor on different element types:

### Textarea (most common)

```html
<textarea id="editor"></textarea>
<script>new NeikiEditor('#editor');</script>
```

### Div

```html
<div id="editor"><p>Existing content</p></div>
<script>new NeikiEditor('#editor');</script>
```

### By DOM reference

```javascript
const element = document.getElementById('editor');
const editor = new NeikiEditor(element);
```

---

## 🔄 Getting Content Back

After the user edits content, retrieve it for saving:

```javascript
// Get HTML content
const html = editor.getContent();

// Get plain text (no HTML tags)
const text = editor.getText();

// Check if editor is empty
const empty = editor.isEmpty();
```

> [!TIP]
> Use the `onChange` callback for real-time content tracking, the `onSave` callback for explicit saves (triggered by **Ctrl+S** or the More menu → Save), or retrieve content on form submit.

---

## 🔗 What's Next?

- **[⚙️ Configuration](Configuration)** — Customize every aspect of the editor
- **[🔧 Toolbar Reference](Toolbar-Reference)** — See all 30+ available buttons
- **[🔗 Integration Guide](Integration-Guide)** — PHP, Vue.js, React examples

---

<div align="center">
  <sub><a href="Home">← Back to Home</a></sub>
</div>
