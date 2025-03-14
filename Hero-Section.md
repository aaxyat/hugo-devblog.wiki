# Hero Section

The hero section is highly customizable. You can choose from several predefined styles or create your own.

## Default Style

The default hero style includes a title, description, and social media links.

```toml
[params.hero]
  style = "default"
  title = "Welcome to DevBlog"
  description = "Exploring the world of technology through a developer's eyes."
```

## Minimal Style

A simplified hero section without social links.

```toml
[params.hero]
  style = "minimal"
  title = "DevBlog"
  description = "A technical blog focused on web development"
```

## Image Background Style

Use an image as the hero background. Both local and external URLs are supported:

```toml
# Local image from your static folder
[params.hero]
  style = "image"
  title = "DevBlog"
  description = "Coding insights and tutorials"
  backgroundImage = "/images/hero-background.jpg"

# OR external URL
[params.hero]
  style = "image"
  title = "DevBlog"
  description = "Coding insights and tutorials"
  backgroundImage = "https://example.com/images/background.jpg"
```

## Custom HTML Style

For complete control, you can provide your own HTML.

```toml
[params.hero]
  style = "custom"
  customHTML = "<section class=\"my-custom-hero\"><div class=\"container\"><h1>My Custom Hero</h1></div></section>"
```

## Custom Links

Add custom buttons to the hero section:

```toml
[params.hero]
  style = "default"
  title = "DevBlog"
  description = "A developer's journey through code"
  
  [[params.hero.customLinks]]
    name = "Documentation"
    url = "/docs"
    icon = "<svg xmlns=\"http://www.w3.org/2000/svg\" width=\"20\" height=\"20\" viewBox=\"0 0 24 24\" fill=\"none\" stroke=\"currentColor\" stroke-width=\"2\" stroke-linecap=\"round\" stroke-linejoin=\"round\"><path d=\"M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z\"></path><path d=\"M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z\"></path></svg>"
    class = "outline"
    target = "_blank"
  
  [[params.hero.customLinks]]
    name = "Download"
    url = "/download"
    class = "primary"
```

## Custom Content

Add custom HTML content to the hero section:

```toml
[params.hero]
  style = "default"
  title = "DevBlog"
  description = "Coding tutorials and insights"
  customContent = "<div class=\"newsletter-signup\"><form><input type=\"email\" placeholder=\"Subscribe to our newsletter\"><button type=\"submit\">Subscribe</button></form></div>"
```

## Other Hero Options

```toml
[params.hero]
  # Custom background color (gradient)
  customBackgroundColor = "linear-gradient(to right, #4b6cb7, #182848)"
  
  # Hide social media links
  hideLinks = false
  
  # Disable hero section completely
  disable = false
```
