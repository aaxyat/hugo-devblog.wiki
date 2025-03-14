# About Page

DevBlog supports both single author and team-based about pages with automatic layout selection.

## About Page Configuration

Create an `index.md` file in a directory called `about` in your content folder (`content/about/index.md`) with the following structure:

```yaml
---
title: "About Us"
description: "Learn more about the team behind this blog"
startYear: 2022
# Important: This tells Hugo to use the about layout
type: "about"
# ...other parameters as documented below...
```

The `type: "about"` parameter is essential to ensure Hugo uses the correct template for the about page.

Create a file at `content/about/index.md`. The theme will automatically detect whether to use a single author or team layout based on the number of authors/team members provided:

```yaml
---
title: "About Us"
description: "Learn more about the team behind this blog"
startYear: 2022
type: "about"

# Customize section titles (optional)
missionTitle: "Our Mission" # or "My Mission" for single author
topicsTitle: "What We Cover" # or "What I Write About" for single author
teamSectionTitle: "Meet Our Team" # only for team layout
authorSectionTitle: "About the Author" # only for single author layout
valuesTitle: "Our Core Values" # only for team layout
connectTitle: "Get in Touch" # Works for both layouts

# Custom intro text for sections (optional)
mission: |
  Custom mission text that will replace the default text.
  You can use **Markdown** formatting here.

connectText: "Custom text for the connect/join section."
valuesIntro: "Custom intro text for values section."

# Either use authors or team (authors is preferred for newer sites)
authors:
  - name: "John Doe"
    title: "Frontend Developer & Technical Writer"
    # Image can be a local path or a full URL
    image: "/images/john.jpg"  # Local image from your static folder
    # image: "https://example.com/images/john.jpg"  # External URL
    bio: |
      Hi there! I'm John, a frontend developer with over 8 years of experience.
      I specialize in TypeScript, React, and modern JavaScript frameworks.
    github: "johndoe"
    twitter: "johndoe"
    linkedin: "johndoe"
    email: "john@example.com"

  - name: "Jane Smith"
    title: "Backend Developer & Editor"
    image: "https://picsum.photos/id/64/200/300.jpg"  # Using an external URL
    bio: "Cloud architecture specialist with expertise in serverless technologies."
    github: "janesmith"
    twitter: "janesmith"
    linkedin: "janesmith"
```

## Layout Auto-Detection

The theme automatically determines whether to use the single author or team layout based on the following:

1. If `layout` is explicitly set to "single" or "team", that layout will be used
2. Otherwise, if multiple authors/team members are found, the team layout is used
3. If only one author is found, the single author layout is used

## Using Legacy Format

For compatibility with older sites, the theme also supports the legacy format with `author` and `team` parameters:

```yaml
# Legacy single author format
author:
  name: "John Doe"
  title: "Frontend Developer"
  image: "/images/john.jpg"
  bio: "..."
  github: "johndoe"
  # ...other social links

# Legacy team format
team:
  - name: "John Doe"
    role: "Frontend Developer"  # 'role' in legacy format instead of 'title'
    image: "/images/john.jpg"
    # ...other fields
```
