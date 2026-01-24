# CLAUDE.md - AI Assistant Guide for King-Jona

This document provides context and guidelines for AI assistants working with this repository.

## Repository Overview

**King-Jona** is a personal GitHub Pages website owned by Ben-Hur-Jona. It uses Jekyll with the `leap-day` theme for static site generation and hosting.

### Purpose
This is an experimental/personal website project - a simple static site hosted on GitHub Pages.

## Project Structure

```
King-Jona/
├── _config.yml      # Jekyll configuration (theme settings)
├── Just for fun     # HTML page with basic content
├── CLAUDE.md        # This file - AI assistant guidelines
└── .git/            # Git repository data
```

### Key Files

| File | Description |
|------|-------------|
| `_config.yml` | Jekyll configuration file. Currently sets `theme: jekyll-theme-leap-day` |
| `Just for fun` | A simple HTML page with basic structure |

## Technology Stack

- **Static Site Generator**: Jekyll (via GitHub Pages)
- **Theme**: [jekyll-theme-leap-day](https://github.com/pages-themes/leap-day)
- **Hosting**: GitHub Pages

## Development Workflow

### Local Development
Since this is a GitHub Pages site, you can:
1. Make changes directly to files
2. Commit and push to trigger GitHub Pages rebuild
3. View the live site at `https://ben-hur-jona.github.io/King-Jona/`

### Branch Strategy
- `master` - Main branch for production content
- Feature branches prefixed with `claude/` for AI-assisted development

### Making Changes

1. **Adding new pages**: Create HTML or Markdown files in the root directory
2. **Modifying theme settings**: Edit `_config.yml`
3. **Adding assets**: Create an `assets/` directory for images, CSS, or JavaScript

## Conventions

### File Naming
- Use descriptive names for content files
- Markdown files (`.md`) are preferred for content pages as Jekyll processes them
- HTML files work directly but won't use Jekyll templating unless they have front matter

### Jekyll Front Matter
For Jekyll to process a file, add front matter at the top:
```yaml
---
layout: default
title: Page Title
---
```

### Git Commits
- Use clear, descriptive commit messages
- Reference issues when applicable
- Keep commits focused on single changes

## Important Notes for AI Assistants

1. **This is a personal project** - Keep changes simple and focused
2. **GitHub Pages limitations** - Only static content; no server-side processing
3. **Theme customization** - The leap-day theme can be customized via `_config.yml` or by overriding theme files
4. **File encoding** - Use UTF-8 encoding for all text files

## Common Tasks

### Add a New Page
```markdown
---
layout: default
title: My New Page
---

# My New Page

Content goes here...
```

### Update Site Configuration
Edit `_config.yml` to change:
- Site title
- Description
- Theme settings
- Custom variables

### Override Theme Styles
Create `assets/css/style.scss` with:
```scss
---
---

@import "{{ site.theme }}";

/* Custom styles below */
```

## Resources

- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Leap Day Theme](https://github.com/pages-themes/leap-day)
