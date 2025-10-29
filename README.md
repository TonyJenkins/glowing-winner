# GitHub Copilot for Python Development - Presentation

A 12-slide RevealJS presentation on effectively using GitHub Copilot in Python development, designed for first-year university students.

## Setup

Before viewing the presentation, you need to download RevealJS:

```bash
# Download and extract RevealJS
curl -L https://github.com/hakimel/reveal.js/archive/refs/tags/4.6.0.tar.gz -o reveal.tar.gz
tar -xzf reveal.tar.gz
mkdir -p reveal.js
cp -r reveal.js-4.6.0/dist reveal.js/
cp -r reveal.js-4.6.0/plugin reveal.js/
rm -rf reveal.tar.gz reveal.js-4.6.0
```

Alternatively, the presentation can use CDN links by editing `presentation.html` to use the CDN URLs instead of local paths.

## Viewing the Presentation

### Option 1: Open Locally
Simply open `presentation.html` in your web browser:
```bash
open presentation.html
# or
xdg-open presentation.html  # Linux
# or
start presentation.html      # Windows
```

### Option 2: Use a Local Server
For the best experience, serve it with a local web server:
```bash
# Using Python
python -m http.server 8000
# Then open http://localhost:8000/presentation.html

# Or using Node.js
npx serve
# Then follow the URL shown
```

## Navigation

- **Next slide:** Space, Arrow Right, or Arrow Down
- **Previous slide:** Arrow Left or Arrow Up
- **Slide overview:** Press `Esc` or `O`
- **Speaker notes:** Press `S`
- **Fullscreen:** Press `F`

## Presentation Content

The presentation covers:
1. Title slide
2. Introduction to GitHub Copilot
3. How GitHub Copilot Works
4. Setting Up Copilot for Python
5. Writing Python Functions with Copilot
6. Code Completion Examples
7. Writing Tests with Copilot
8. Best Practices
9. Common Pitfalls to Avoid
10. Tips for Students
11. Resources and Learning More
12. Q&A/Summary

## Features

- 🎨 Purple-themed design
- 💻 Syntax-highlighted Python code examples
- 📱 Responsive layout
- ⌨️ Keyboard navigation
- 🎯 Student-focused content

## Technology

Built with [RevealJS](https://revealjs.com/) - a framework for creating beautiful presentations using HTML.