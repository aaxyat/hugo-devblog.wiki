# Archive Page

DevBlog comes with a built-in archive page that organizes all your blog posts by year in a clean, scannable format.

## Basic Setup

Create a file at `content/archive.md`:

```yaml
---
title: "Archive"
description: "Browse all posts by date"
layout: "archive"
---
```

## Archive Configuration

Customize the archive page appearance in your site configuration:

```toml
[params.archive]
  # Choose layout style: "standard" (default) or "compact"
  style = "standard"
  
  # Enable search functionality for archive page
  showSearch = true
```

### Standard Style

The standard style displays each post with its date, title, summary, and meta information, organized by year.

### Compact Style

The compact style shows a more condensed list with just dates and titles, perfect for sites with many posts.
