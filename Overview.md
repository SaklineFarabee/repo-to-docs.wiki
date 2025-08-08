# Overview to Docusaurus
This project leverages **Docusaurus** to build a static website primarily for *technical documentation*. It enables users to write content using *Markdown*, configure the entire site's structure and appearance, and then easily *deploy* it online. The system supports *local development* for real-time preview and provides clear navigation through *sidebars*, making information well-organized and accessible.


## Visual Overview.

```mermaid
flowchart TD
    A0["Docusaurus Configuration
"]
    A1["Markdown Content
"]
    A2["Documentation Sidebars
"]
    A3["Site Deployment
"]
    A4["Local Development Environment
"]
    A5["Theming and Styling
"]
    A0 -- "Configures content" --> A1
    A0 -- "References structure" --> A2
    A0 -- "Informs deployment" --> A3
    A0 -- "Defines appearance" --> A5
    A2 -- "Organizes documents" --> A1
    A3 -- "Executes based on" --> A0
    A4 -- "Utilizes configuration" --> A0
    A4 -- "Previews content" --> A1
    A4 -- "Tests styling" --> A5
```

## Chapters

1. [Docusaurus Configuration
](01_docusaurus_configuration_.md)
2. [Markdown Content
](02_markdown_content_.md)
3. [Documentation Sidebars
](03_documentation_sidebars_.md)
4. [Local Development Environment
](04_local_development_environment_.md)
5. [Theming and Styling
](05_theming_and_styling_.md)
6. [Site Deployment
](06_site_deployment_.md)