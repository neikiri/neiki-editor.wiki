# 🔗 Integration Guide

Learn how to integrate Neiki Editor into your existing projects — PHP, Vue.js, React, or plain AJAX.

---

## 🐘 PHP Integration

### Using the PHP Helper (Recommended)

Neiki Editor ships with a PHP helper class in `php/neiki-editor.php` that handles asset loading, rendering, and HTML sanitization.

> [!TIP]
> The PHP helper is the easiest way to integrate the editor into any PHP project — CMS, blog, admin panel, or custom application.

#### Step 1 — Include the helper

```php
<?php require_once 'path/to/php/neiki-editor.php'; ?>
```

#### Step 2 — Output assets in `<head>`

```php
<head>
    <?= NeikiEditor::assets() ?>
</head>
```

This outputs both the CSS `<link>` and JS `<script>` tags. It prevents duplicate includes if called multiple times.

#### Step 3 — Render the editor

```php
<form method="POST" action="save.php">
    <?= NeikiEditor::render('content', $article->body, [
        'minHeight' => 400,
        'placeholder' => 'Write your article...',
        'theme' => 'light'
    ]) ?>
    <button type="submit">Save</button>
</form>
```

#### Step 4 — Sanitize on save

```php
<?php
// save.php
require_once 'path/to/php/neiki-editor.php';

$cleanHTML = NeikiEditor::sanitize($_POST['content']);

// Save to database
$stmt = $pdo->prepare('UPDATE articles SET body = ? WHERE id = ?');
$stmt->execute([$cleanHTML, $articleId]);
```

> [!CAUTION]
> **Always sanitize** user-submitted HTML before saving to a database. The `NeikiEditor::sanitize()` method strips dangerous tags (`<script>`, `<iframe>`, etc.), event handler attributes (`onclick`, `onerror`), and `javascript:` protocol URLs.

#### PHP Helper API Reference

| Method | Description |
|--------|-------------|
| `NeikiEditor::assets()` | Output CSS & JS tags from CDN. Call once per page. |
| `NeikiEditor::assets(true, '/path/to/dist')` | Use local files instead of CDN. |
| `NeikiEditor::render($id, $content, $options)` | Render a `<textarea>` with auto-initialization script. |
| `NeikiEditor::sanitize($html)` | Sanitize HTML — strips dangerous tags and attributes. |

#### Using Local Assets

If you're hosting the editor files yourself instead of using CDN:

```php
<?= NeikiEditor::assets(true, '/assets/vendor/neiki-editor/dist') ?>
```

---

### Manual PHP Integration

If you prefer not to use the helper class:

```php
<head>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/neikiri/neiki-editor@2.1.0/dist/neiki-editor.css">
    <script src="https://cdn.jsdelivr.net/gh/neikiri/neiki-editor@2.1.0/dist/neiki-editor.js"></script>
</head>

<body>
    <form method="POST" action="save.php">
        <textarea id="editor" name="content"><?= htmlspecialchars($article->body) ?></textarea>
        <button type="submit">Save</button>
    </form>

    <script>
        const editor = new NeikiEditor('#editor');
    </script>
</body>
```

> [!IMPORTANT]
> When outputting user content into a `<textarea>`, always use `htmlspecialchars()` to prevent XSS. The PHP helper handles this automatically.

---

## 💾 AJAX Save

Save content asynchronously without a full page refresh.

### Using `onSave` (Recommended)

The `onSave` callback is triggered when the user presses **Ctrl+S** or clicks **Save** in the More menu (⋯):

```javascript
const editor = new NeikiEditor('#editor', {
    onSave: function(content) {
        fetch('/api/articles/save', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'X-CSRF-TOKEN': document.querySelector('meta[name="csrf-token"]').content
            },
            body: JSON.stringify({ content })
        })
        .then(response => response.json())
        .then(data => console.log('Saved:', data))
        .catch(error => console.error('Save failed:', error));
    }
});
```

### Using `onChange` with Debounce

For auto-saving on every content change:

```javascript
const editor = new NeikiEditor('#editor', {
    onChange: debounce(function(content) {
        fetch('/api/articles/save', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'X-CSRF-TOKEN': document.querySelector('meta[name="csrf-token"]').content
            },
            body: JSON.stringify({ content })
        })
        .then(response => response.json())
        .then(data => console.log('Saved:', data))
        .catch(error => console.error('Save failed:', error));
    }, 2000)
});

// Simple debounce utility
function debounce(fn, delay) {
    let timer;
    return function(...args) {
        clearTimeout(timer);
        timer = setTimeout(() => fn.apply(this, args), delay);
    };
}
```

> [!TIP]
> Use `onSave` for explicit saves (user-initiated), or `onChange` with debounce for auto-saving. A 2-second debounce prevents excessive API calls while the user is typing.

---

## 🟢 Vue.js

### Vue 3 (Composition API)

```vue
<template>
    <textarea ref="editorEl"></textarea>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';

const props = defineProps({
    modelValue: { type: String, default: '' }
});

const emit = defineEmits(['update:modelValue']);

const editorEl = ref(null);
let editorInstance = null;

onMounted(() => {
    editorInstance = new NeikiEditor(editorEl.value, {
        onChange: (content) => {
            emit('update:modelValue', content);
        }
    });

    if (props.modelValue) {
        editorInstance.setContent(props.modelValue);
    }
});

onBeforeUnmount(() => {
    editorInstance?.destroy();
});
</script>
```

**Usage:**

```vue
<template>
    <NeikiEditorComponent v-model="article.body" />
</template>
```

### Vue 2 (Options API)

```vue
<template>
    <textarea ref="editor"></textarea>
</template>

<script>
export default {
    props: {
        value: { type: String, default: '' }
    },
    mounted() {
        this.editor = new NeikiEditor(this.$refs.editor, {
            onChange: (content) => {
                this.$emit('input', content);
            }
        });
        if (this.value) {
            this.editor.setContent(this.value);
        }
    },
    beforeDestroy() {
        this.editor?.destroy();
    }
}
</script>
```

> [!NOTE]
> Make sure to call `editor.destroy()` in your component's unmount/destroy lifecycle hook to prevent memory leaks.

---

## ⚛️ React

### Functional Component with Hooks

```jsx
import { useEffect, useRef, useCallback } from 'react';

function NeikiEditorComponent({ value, onChange, options = {} }) {
    const textareaRef = useRef(null);
    const editorRef = useRef(null);
    const onChangeRef = useRef(onChange);

    // Keep callback ref updated
    useEffect(() => {
        onChangeRef.current = onChange;
    }, [onChange]);

    useEffect(() => {
        if (!textareaRef.current) return;

        editorRef.current = new NeikiEditor(textareaRef.current, {
            ...options,
            onChange: (content) => {
                onChangeRef.current?.(content);
            }
        });

        if (value) {
            editorRef.current.setContent(value);
        }

        return () => {
            editorRef.current?.destroy();
            editorRef.current = null;
        };
    }, []); // Initialize once

    return <textarea ref={textareaRef} defaultValue={value} />;
}

export default NeikiEditorComponent;
```

**Usage:**

```jsx
import NeikiEditorComponent from './NeikiEditorComponent';

function ArticleForm() {
    const [content, setContent] = useState('');

    return (
        <NeikiEditorComponent
            value={content}
            onChange={setContent}
            options={{ minHeight: 400, theme: 'dark' }}
        />
    );
}
```

> [!CAUTION]
> Do **not** pass `value` as a dependency to the `useEffect` that creates the editor. This would destroy and recreate the editor on every content change. Use `setContent()` to update content imperatively if needed.

---

## 🧱 Laravel Blade

```blade
{{-- resources/views/components/editor.blade.php --}}

@once
@push('styles')
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/neikiri/neiki-editor@2.1.0/dist/neiki-editor.css">
@endpush
@push('scripts')
<script src="https://cdn.jsdelivr.net/gh/neikiri/neiki-editor@2.1.0/dist/neiki-editor.js"></script>
@endpush
@endonce

<textarea id="{{ $id }}" name="{{ $name }}">{!! e($value ?? '') !!}</textarea>

@push('scripts')
<script>
    new NeikiEditor('#{{ $id }}', @json($options ?? []));
</script>
@endpush
```

**Usage in a Blade view:**

```blade
<form method="POST" action="{{ route('articles.store') }}">
    @csrf
    <x-editor id="content" name="content" :value="$article->body" :options="['minHeight' => 400]" />
    <button type="submit">Save</button>
</form>
```

---

## 📋 Integration Checklist

Use this checklist to ensure a complete integration:

- [ ] **Assets included** — CSS before JS, loaded once per page
- [ ] **Textarea has unique ID** — required for initialization
- [ ] **Editor initialized after DOM ready** — place `<script>` after the textarea or use `DOMContentLoaded`
- [ ] **Content sanitized server-side** — never trust raw HTML from the client
- [ ] **Destroy on unmount** — call `editor.destroy()` in SPA component cleanup
- [ ] **CSRF token included** — for AJAX save requests (if applicable)

---

## 🔗 Related Pages

- **[🚀 Getting Started](Getting-Started)** — Installation and first steps
- **[⚙️ Configuration](Configuration)** — All configuration options
- **[🔌 Plugin API](Plugin-API)** — Extend with custom plugins

---

<div align="center">
  <sub><a href="Home">← Back to Home</a></sub>
</div>
