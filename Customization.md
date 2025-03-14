# Customization

## Custom CSS

You can add your own CSS by creating a file at `assets/css/custom.css` and then referencing it in your config:

```toml
[params]
  customCSS = ["css/custom.css"]
```

## Custom Scripts

Add custom JavaScript:

```toml
[params]
  customJS = ["js/custom.js"]
```

## Content Organization

DevBlog expects your content to be organized as follows:

- Blog posts: `content/posts/`
- About page: `content/about/`
- Archive: Automatically generated from `content/posts/`

## Front Matter for Posts

```yaml
---
title: "Getting Started with Hugo"
date: 2023-01-01
author: "John Doe"
description: "A beginner's guide to creating a blog with Hugo"
tags: ["hugo", "tutorial", "beginner"]
categories: ["tutorials"]
---
```

> Note: Reading time is automatically calculated based on content length. You don't need to specify it manually in the front matter.
