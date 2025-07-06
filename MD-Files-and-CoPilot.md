# What CoPilot and Grok Taught Me About MD Files and GitHub Wiki Pages

## Introduction

Markdown (.md) files and GitHub wiki pages are essential tools for documenting your projects. With Visual Studio Code (VS Code) and GitHub Copilot, creating and maintaining these documents becomes much easier and more efficient.

---

## 1. Getting Started with Markdown

- **Markdown Basics:** Use `#` for headings, `*` or `-` for lists, and triple backticks for code blocks.
- **Preview:** In VS Code, press `Ctrl+Shift+V` to preview your Markdown file live.
- **Shortcuts:** VS Code offers shortcuts for formatting (e.g., `Ctrl+B` for bold, `Ctrl+I` for italics).

---

## 2. Creating and Editing GitHub Wiki Pages

- **Accessing the Wiki:** On your GitHub repo, click the “Wiki” tab to start.
- **Page Structure:** Organize pages with clear titles and use links (`[Page Name](Page-Name)`) for navigation.
- **Cloning the Wiki:** You can clone your wiki as a separate Git repo for offline editing:
  ```
  git clone https://github.com/your-username/your-repo.wiki.git
  ```
- **Editing Locally:** Edit `.md` files in VS Code, then push changes back to the wiki repo.

---

## 3. How Copilot Makes It Easier

- **Content Suggestions:** GitHub Copilot can suggest Markdown content, code snippets, and formatting as you type.
- **Templates:** Ask Copilot to generate templates for README files, contribution guides, or API docs.
- **Consistency:** Copilot helps maintain consistent formatting and style across your documentation.

---

## 4. Tips and Best Practices

- **Keep It Simple:** Use clear headings and concise language.
- **Link Wisely:** Use relative links for easy navigation between pages.
- **Use Tables and Lists:** Organize information for better readability.
- **Version Control:** Treat your documentation like code—commit changes with meaningful messages.

---

## 5. Useful VS Code Extensions

- **Markdown All in One:** Enhances Markdown editing with shortcuts and table of contents generation.
- **GitHub Copilot:** AI-powered code and content suggestions.
- **Markdown Preview Enhanced:** Advanced preview features for Markdown files.

---

## 6. Issues Observed
- **Title Repeats?** On my local file system, my MD files start with the H1 (tag) MD symbol and title of the page. I'm not comfortable with how it says the same thing twice, so I also asked Grok about it. See the image below from the first version of the page, show the repeating title.

![An example of the repeating title issue, on github wiki pages.](https://pbs.twimg.com/grok-img-share/1941423022058962944.jpg)


## 7. What Grok Said about the Issue
See [Grok's observations, suggestions, and work arounds.](https://x.com/i/grok/share/8IMneSN9c6DTYnExIMwIZ4wap)
 


## Conclusion

With VS Code and GitHub Copilot, writing and maintaining Markdown files and GitHub wiki pages is faster and more enjoyable. Use these tools to keep your project documentation clear, up-to-date, and helpful for everyone.
