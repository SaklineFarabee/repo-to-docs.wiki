# Chapter 2:

In [Chapter 1: Docusaurus Configuration](https://github.com/SaklineFarabee/repo-to-docs/wiki/Docusaurus-Configuration), we learned about `docusaurus.config.js`, which is like the blueprint for your website. It tells Docusaurus the site's name, where things generally go, and what features to include. But a blueprint alone doesn't make a house a home, right? You need to fill it with furniture, decorations, and actual living spaces!

This is where **Markdown Content** comes in. It's the "stuff" you put inside your website's pages. Think of it as the actual chapters of a book, where each file contains the text, images, and links for a specific topic.

**So, what problem does Markdown Content solve?**

You've got your website's structure defined by the blueprint (`docusaurus.config.js`), but how do you write the actual words and create the pages your users will read? How do you add a new section about, say, "Getting Started with Docusaurus" or explain a feature of your project?

Markdown Content is the answer! It's how you write the actual documentation articles, blog posts, or any informational page on your Docusaurus site.

## Understanding Your Website's Story Pages

Let's break down what Markdown Content means in Docusaurus.

### 1. Markdown: A Simple Way to Write

Before we dive into Docusaurus files, let's quickly understand "Markdown." Markdown is a super easy way to write formatted text (like bold, italics, headings, lists, and links) using plain text. It's designed to be simple to read and write.

Imagine you're writing a note, and you want to make a heading or a bulleted list. Instead of complex word processor buttons, Markdown uses simple symbols:

```markdown
# My Main Heading

This is a paragraph of **bold text** and *italic text*.

- Item one
- Item two
```

When Docusaurus sees this, it magically turns it into a beautiful web page!

### 2. Markdown Files: Your Website's Chapters

In Docusaurus, your actual content lives in files that end with `.md` (for Markdown) or `.mdx` (for Markdown with extra features like React components, which we won't cover in depth here).

These files are typically placed in specific folders. For your documentation, they usually go into the `docs` folder.

```
my-docusaurus-site/
├── docusaurus.config.js
└── docs/             <-- Your documentation files go here!
    ├── intro.md      <-- This could be your "Introduction" page
    └── tutorial-basics/
        └── create-a-document.md
        └── ...
```

Each `.md` file usually becomes one page on your website.

### 3. Front Matter: The ID Card for Your Page

Now, here's a crucial part of Markdown Content in Docusaurus: **Front Matter**.

Think of Front Matter like an "ID card" or an "index card" for each page of your website. It's a special section at the very top of your Markdown file that provides important metadata (data *about* your data) for that specific page.

Docusaurus uses this "ID card" to understand things like:

*   What is the official title of this page?
*   Where should it appear in the navigation sidebar?
*   Who wrote it?
*   What categories or "tags" does it belong to?

Front Matter is written in a simple format called YAML and is always enclosed by three hyphens (`---`) at the top and three hyphens at the bottom.

```markdown
---
title: My Page Title      <-- This is Front Matter!
sidebar_position: 1
---

This is the actual content of my page.
```

## Creating Your First Markdown Page

Let's put this into practice and create a new documentation page for your Docusaurus site. Our goal is to create a simple "Welcome" page.

1.  **Open your project's `docs` folder**: In your Docusaurus project, find the `docs` folder. This is the default place for your documentation articles.
2.  **Create a new file**: Inside the `docs` folder, create a new file named `welcome.md`.
3.  **Add content**: Open `welcome.md` and add the following Markdown content, including the essential "Front Matter":

```markdown
---
sidebar_position: 1
title: Welcome to Our Docs!
description: A friendly introduction to our project documentation.
---

# Welcome!

Hello there! This is your very first page of content for your Docusaurus website.

You can write all your documentation here using **Markdown**.

Here are some things you can do:

*   Create lists
*   Add **bold** text
*   Use *italic* text
*   Include [links to other pages](https://docusaurus.io/)

We hope you find this tutorial helpful!
```

Let's break down the **Front Matter** properties we used:

*   `sidebar_position: 1`: This tells Docusaurus where this page should appear in your documentation's sidebar navigation. A lower number means it appears higher up. We'll learn more about sidebars in [Documentation Sidebars](03_documentation_sidebars_.md).
*   `title: Welcome to Our Docs!`: This is the main title that will appear at the top of your web page and in the browser tab.
*   `description: A friendly introduction to our project documentation.`: This provides a short summary of your page, which can be useful for search engines and social media previews.

The rest of the file is just standard Markdown syntax, which Docusaurus will convert into a nicely formatted web page.

## How Docusaurus Uses Markdown Content

When you run your Docusaurus site, it goes through a quick process to turn your simple Markdown files into beautiful web pages.

```mermaid
sequenceDiagram
    participant You
    participant DocusaurusApp as Docusaurus Application
    participant MarkdownFile as Your Markdown File (e.g., welcome.md)
    participant WebsiteBuilder

    You->>MarkdownFile: Create/Edit your content file
    DocusaurusApp->>MarkdownFile: Scans the 'docs' folder for files
    MarkdownFile-->>DocusaurusApp: Sends content and front matter
    DocusaurusApp->>WebsiteBuilder: Processes and converts Markdown to HTML
    WebsiteBuilder-->>DocusaurusApp: Generates the full HTML web page
    DocusaurusApp-->>You: Displays the new page on your website
    Note over DocusaurusApp: Front matter provides metadata like title and sidebar position.
```

1.  **You create or update a Markdown file**: You save your `welcome.md` file in the `docs` folder.
2.  **Docusaurus scans for content**: When you tell Docusaurus to build or start your site (which we'll cover in [Local Development Environment](04_local_development_environment_.md)), it looks through your configured content folders (like `docs`).
3.  **Docusaurus reads the file**: It finds your `welcome.md` file.
4.  **Processes Front Matter**: It first reads the "Front Matter" section (`---` to `---`) to understand the page's title, position, and other metadata.
5.  **Converts Markdown**: Then, it takes the Markdown text you wrote and converts it into standard web page code (HTML).
6.  **Builds the page**: Docusaurus combines the converted HTML with its built-in styling and layout (based on your [Docusaurus Configuration](01_docusaurus_configuration_.md) and [Theming and Styling](05_theming_and_styling_.md)) to create a complete, ready-to-view web page.
7.  **Displays the page**: Your new "Welcome to Our Docs!" page is now live and accessible on your website!

### A Peek Under the Hood

The `docs` folder is crucial. It's where the `@docusaurus/plugin-content-docs` (part of the `classic` preset from [Docusaurus Configuration](01_docusaurus_configuration_.md)) expects to find your documentation content.

```
// Conceptual view of how Docusaurus processes a Markdown file
// Docusaurus has internal logic that:

// 1. Locates a file like 'docs/welcome.md'
const filePath = 'docs/welcome.md';

// 2. Reads its content
const fileContent = `
---
sidebar_position: 1
title: Welcome to Our Docs!
---

# Welcome!

This is my content.
`;

// 3. Separates Front Matter from Markdown body
const frontMatter = {
  sidebar_position: 1,
  title: 'Welcome to Our Docs!',
};
const markdownBody = '# Welcome!\n\nThis is my content.';

// 4. Converts Markdown to HTML
const htmlOutput = '<h1>Welcome!</h1><p>This is my content.</p>';

// 5. Combines with theme and other settings to render a full page
// ... resulting in a beautiful webpage for "Welcome to Our Docs!"
```

This conceptual process shows how Docusaurus intelligently reads your files, understands their "ID cards" (Front Matter), and transforms your simple Markdown into a fully functional web page.

## Conclusion

You've just learned how to create the actual content for your Docusaurus website using Markdown files and the important "Front Matter" section. These files are the chapters of your website's story, allowing you to easily write and structure your information.

Now that you know how to create individual content pages, the next step is to learn how to organize them into a clear and navigable structure. Get ready to explore [Documentation Sidebars](03_documentation_sidebars_.md)!

---
