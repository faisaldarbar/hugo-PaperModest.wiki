# 🏠 Custom Home Layout (`customhome`)

PaperModest introduces a new layout option called `customhome` that allows you to create a clean, post-free landing page if you don't like the other available plug and play layout options from the original theme.

## Why?

In the original Hugo PaperMod, if you set:

```yaml
mainSections: ["posts"]
```

You’ll get a list of posts displayed below your custom homepage content — even when you don’t want it. This is often undesirable if you're building a landing page or portfolio-style site.

## How to Use
Create or edit your homepage file at content/_index.md:

```yaml
---
title: "Home"
layout: "customhome"
---
Welcome to my site! This is a custom landing page.
```
The customhome layout will render only the page content. It will not include post lists, even if mainSections is set.

## Layout Template
The layout is defined in the theme as:

```html
{{ define "main" }}
<main class="main">
  <div class="container">
    <div class="content">
      {{ .Content }}
    </div>
  </div>
</main>
{{ end }}
```

## Tips

- You can use Markdown in _index.md to add images, buttons, links, etc.
- For a full hero section or grid layout, customize the customhome.html further.