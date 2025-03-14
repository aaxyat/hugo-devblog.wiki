# Basic Configuration

Here's a basic configuration for your `hugo.toml` (formerly `config.toml`):

```toml
baseURL = "https://example.com/"
languageCode = "en-us"
title = "DevBlog"
theme = "devblog"

[params]
  description = "A modern blog for developers, sharing insights and experiences in the world of technology."
```

> Note: Hugo now uses `hugo.toml` as the default configuration filename, though `config.toml` is still supported for backward compatibility.

## Favicon Configuration

Configure your site's favicon by adding these parameters to your `hugo.toml`:

```toml
[params]
  # For complete set of favicons (recommended)
  favicon = "/favicon"  # Points to static/favicon/ directory
  
  # OR for simple favicon
  favicon = "/favicon.ico"  # Points to static/favicon.ico
```

Place your favicon files in either:

1. Complete set (recommended):
   ```
   static/
   └── favicon/
       ├── favicon-16x16.png
       ├── favicon-32x32.png
       ├── apple-touch-icon.png
       └── site.webmanifist
   ```

2. Simple approach:
   ```
   static/
   └── favicon.ico
   ```
