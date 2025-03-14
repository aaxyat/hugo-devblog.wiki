# Footer Configuration

The footer is highly customizable with multiple sections that can be configured via your site's configuration file.

## About Section

Customize the about section in the footer:

```toml
[params.footer]
  aboutTitle = "About DevBlog"  # Default: "About [site.Title]"
  aboutContent = "A custom about text for the footer that can be different from the site description."
  
  # Add buttons below about text (optional)
  [[params.footer.aboutButtons]]
    name = "Contact"
    url = "/contact"
    icon = "<svg xmlns=\"http://www.w3.org/2000/svg\" width=\"18\" height=\"18\" viewBox=\"0 0 24 24\" fill=\"none\" stroke=\"currentColor\" stroke-width=\"2\" stroke-linecap=\"round\" stroke-linejoin=\"round\"><path d=\"M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z\"></path></svg>"
  
  [[params.footer.aboutButtons]]
    name = "Subscribe"
    url = "#newsletter"
    class = "primary"
```

## Quick Links

Customize the links section in the footer:

```toml
[params.footer]
  linksTitle = "Navigation"  # Default: "Quick Links"
  
  # Custom links (optional - if not provided, standard Home/About/Archive links will be used)
  [[params.footer.customLinks]]
    name = "Home"
    url = "/"
  
  [[params.footer.customLinks]]
    name = "Blog"
    url = "/posts"
  
  [[params.footer.customLinks]]
    name = "Projects"
    url = "/projects"
  
  [[params.footer.customLinks]]
    name = "Documentation"
    url = "/docs"
    target = "_blank"
```

## Social Links Section

Add a social media section to the footer:

```toml
[params.footer]
  showSocialSection = true
  socialTitle = "Connect With Me"  # Default: "Connect"
  
  # Uses the same social profiles from params.social + any custom ones below
  [[params.footer.customSocialLinks]]
    name = "RSS"
    url = "/index.xml"
    icon = "<svg xmlns=\"http://www.w3.org/2000/svg\" width=\"20\" height=\"20\" viewBox=\"0 0 24 24\" fill=\"none\" stroke=\"currentColor\" stroke-width=\"2\" stroke-linecap=\"round\" stroke-linejoin=\"round\"><path d=\"M4 11a9 9 0 0 1 9 9\"></path><path d=\"M4 4a16 16 0 0 1 16 16\"></path><circle cx=\"5\" cy=\"19\" r=\"1\"></circle></svg>"
```

## Custom Sections

Add additional custom sections to the footer:

```toml
[params.footer]
  extendedLayout = true  # Changes layout to support multiple columns
  
  [[params.footer.customSections]]
    title = "Resources"
    
    [[params.footer.customSections.links]]
      name = "Getting Started Guide"
      url = "/getting-started"
    
    [[params.footer.customSections.links]]
      name = "Documentation"
      url = "/docs"
    
    [[params.footer.customSections.links]]
      name = "API Reference"
      url = "/api"
  
  [[params.footer.customSections]]
    title = "Legal"
    content = "© 2024 Example Corp. [Privacy Policy](/privacy) · [Terms of Service](/terms)"
```

## Copyright and Credits

Customize the copyright notice and theme credits:

```toml
[params.footer]
  copyright = "&copy; 2024 Your Company. Some rights reserved."
  showCredits = false  # Set to false to remove "Powered by Hugo | Theme DevBlog"
```
