# CLAUDE.md - AI Assistant Guide for King-Jona Repository

**Last Updated:** 2026-01-22
**Repository:** Ben-Hur-Jona/King-Jona
**Type:** GitHub Pages Site (Jekyll-based)

---

## Repository Overview

This is a minimal GitHub Pages project created in June 2020 as an experimental/learning repository. The repository contains basic HTML content served through GitHub Pages with Jekyll's "leap-day" theme.

### Quick Facts
- **Primary Language:** HTML
- **Framework:** Jekyll (GitHub Pages)
- **Size:** ~165KB (minimal footprint)
- **Active Development:** No (last commit: June 2020)
- **Purpose:** Personal experimental site ("Just for fun")

---

## Codebase Structure

```
King-Jona/
├── .git/              # Git version control metadata
├── Just for fun       # Main HTML content file (170 bytes)
├── _config.yml        # Jekyll configuration (28 bytes)
└── CLAUDE.md          # This file - AI assistant guide
```

### Directory Details

**Root Level Only:**
- No subdirectories for organization
- All content files stored at root
- Extremely flat structure

---

## File Inventory

### `Just for fun` (HTML Content)
**Path:** `/home/user/King-Jona/Just for fun`
**Purpose:** Primary HTML content page
**Content:**
```html
<!DOCTYPE html>
  <html>
    <head>
      <meta charset - "utf-B">
      <title>My New Website</title>
    </head>
    <body>
      <p>whats up</p>
    </body>
  </html>
```

**Notes:**
- Contains a syntax error in meta tag: `charset - "utf-B"` (should be `charset="utf-8"`)
- Minimal content with single paragraph
- Unconventional filename with space

### `_config.yml` (Jekyll Configuration)
**Path:** `/home/user/King-Jona/_config.yml`
**Purpose:** Configure Jekyll theme for GitHub Pages
**Content:**
```yaml
theme: jekyll-theme-leap-day
```

**Notes:**
- Single configuration line
- Uses pre-built Jekyll theme from GitHub
- No custom build settings or plugins

---

## Development Workflows

### Git History
The repository has a minimal commit history from June 2020:

```
Commit 3b67dfe - "Set theme jekyll-theme-leap-day"     (Most recent)
Commit 9723862 - "Update Just for fun"
Commit baf0bf5 - "Create Just for fun"                 (Initial)
```

**Development Pattern:**
1. Initial HTML file creation
2. Minor content update
3. Jekyll theme configuration

### Current Branch
- **Working Branch:** `claude/claude-md-mkpypz526rr4zu58-dc04k`
- **Main Branch:** Not explicitly set
- **Remote:** Local proxy at `127.0.0.1:36655`

---

## Key Conventions

### File Naming
- **Unconventional:** The main HTML file uses spaces in filename (`Just for fun`)
- **Standard:** Configuration follows Jekyll conventions (`_config.yml`)

### Code Style
- **HTML:** Basic structure, no linting or validation enforced
- **Indentation:** Mix of spaces (appears to use 2 spaces)
- **No code style guides** or formatters configured

### Known Issues in Existing Code
1. **Invalid HTML Meta Tag** in `Just for fun:4`
   - Current: `<meta charset - "utf-B">`
   - Should be: `<meta charset="utf-8">`
2. **Non-standard encoding declaration:** "utf-B" is not valid (should be "UTF-8")

---

## Missing Infrastructure

The following common development elements are **NOT present:**

- ❌ No `README.md` file
- ❌ No `.gitignore`
- ❌ No `LICENSE` file
- ❌ No dependency management (package.json, Gemfile, etc.)
- ❌ No testing framework or test files
- ❌ No CI/CD pipelines (.github/workflows/)
- ❌ No build scripts or automation
- ❌ No linting or code quality tools
- ❌ No documentation folder
- ❌ No issue templates or PR templates
- ❌ No contributing guidelines

---

## Deployment Information

### GitHub Pages
**Status:** Configured for GitHub Pages deployment
**Build System:** Automatic Jekyll build by GitHub
**Theme:** jekyll-theme-leap-day
**URL Pattern:** Typically `https://<username>.github.io/King-Jona/`

**Deployment Process:**
1. Push changes to repository
2. GitHub automatically detects Jekyll configuration
3. GitHub builds site with specified theme
4. Site deployed to GitHub Pages

**No manual build required** - GitHub Pages handles everything automatically.

---

## AI Assistant Guidelines

### When Making Changes

#### 1. **HTML Files**
- **Fix existing errors** if improving the codebase (e.g., the meta charset issue)
- **Use proper HTML5 syntax** and validation
- **Consider accessibility** (add alt text, semantic HTML, etc.)
- **Test locally** if adding significant changes

#### 2. **Jekyll Configuration**
- **Keep it minimal** unless explicitly asked to expand
- **Follow Jekyll conventions** for configuration
- **Document any new settings** in comments or this file

#### 3. **File Naming**
- **Respect existing conventions** even if unconventional (e.g., "Just for fun")
- **Use standard conventions** for new files (lowercase, hyphens, no spaces)
- **Update this guide** if changing file structure

### Git Workflow for AI Assistants

#### Branch Strategy
- **Always develop on:** `claude/claude-md-mkpypz526rr4zu58-dc04k` (current session branch)
- **Branch naming:** Must start with `claude/` and end with matching session ID
- **Never push to:** main/master without permission

#### Commit Guidelines
```bash
# Good commit messages:
"Fix HTML meta charset syntax error"
"Add comprehensive CLAUDE.md documentation"
"Update Jekyll configuration with custom settings"

# Bad commit messages:
"Update"
"Fix stuff"
"Changes"
```

#### Push Protocol
```bash
# Always use -u flag for branch tracking
git push -u origin claude/claude-md-mkpypz526rr4zu58-dc04k

# Retry on network errors (up to 4 times)
# With exponential backoff: 2s, 4s, 8s, 16s
```

### Best Practices

1. **Read Before Modifying**
   - Always read existing files before making changes
   - Understand context before proposing modifications

2. **Minimal Changes**
   - Only change what's requested
   - Avoid over-engineering for this minimal project
   - Don't add unnecessary abstractions

3. **Document Updates**
   - Keep this CLAUDE.md file current
   - Update file inventory if structure changes
   - Note any new conventions or patterns

4. **Respect Project Nature**
   - This is an experimental/personal project
   - Maintain simplicity unless asked otherwise
   - Don't impose enterprise patterns on hobby code

5. **Test Your Changes**
   - Validate HTML syntax
   - Check Jekyll configuration compatibility
   - Ensure GitHub Pages will build successfully

### Common Tasks

#### Adding New Pages
```bash
# 1. Create HTML file at root
# 2. Update _config.yml if needed
# 3. Commit and push
# 4. Update CLAUDE.md file inventory
```

#### Modifying Theme
```bash
# 1. Update theme in _config.yml
# 2. Test compatibility with existing content
# 3. Document theme change in git commit
```

#### Fixing HTML Issues
```bash
# 1. Read the file first
# 2. Make targeted fixes
# 3. Validate HTML5 syntax
# 4. Commit with descriptive message
```

---

## Future Considerations

### Recommended Additions (if project grows)

1. **README.md** - Basic project description and setup
2. **.gitignore** - Ignore Jekyll build artifacts (_site/, .sass-cache/, etc.)
3. **LICENSE** - Choose appropriate open source license
4. **Custom CSS/JS** - If design customization needed
5. **Content organization** - Create directories if adding multiple pages
6. **Build testing** - Local Jekyll setup for testing before push

### Not Recommended (unless specifically requested)

- ❌ Complex build pipelines (overkill for this project)
- ❌ Testing frameworks (no dynamic functionality to test)
- ❌ Multiple environments (GitHub Pages is sufficient)
- ❌ Dependency management (no dependencies beyond Jekyll theme)

---

## Troubleshooting

### Common Issues

**Issue:** HTML not rendering correctly on GitHub Pages
**Solution:** Validate HTML syntax, check Jekyll build logs

**Issue:** Theme not applying
**Solution:** Verify theme name in `_config.yml`, check GitHub Pages supports theme

**Issue:** File not found (404)
**Solution:** Check filename matches exactly (case-sensitive, spaces included)

**Issue:** Push fails with 403 error
**Solution:** Ensure branch name starts with `claude/` and ends with session ID

---

## Contact & History

**Repository Owner:** Ben-Hur-Jona
**Created:** June 2020
**Last Active Commit:** June 2020 (3b67dfe)
**CLAUDE.md Created:** January 22, 2026

---

## Version History of This Guide

- **v1.0** (2026-01-22) - Initial creation with comprehensive repository analysis

---

**End of AI Assistant Guide**
