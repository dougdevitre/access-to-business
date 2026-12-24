# Apps

## intake-app.html

A self-contained React intake assessment app that helps founders identify their startup stage and priorities.

Built as a single HTML file with no external dependencies -- open it in any browser to use.

```mermaid
flowchart LR
    A["Open App"] --> B["Answer Questions"]
    B --> C["Get Stage 0-4"]
    C --> D["Start /start Session"]

    style A fill:#4a90d9,stroke:#2c5f8a,color:#fff
    style B fill:#f5a623,stroke:#c47d10,color:#fff
    style C fill:#7b68ee,stroke:#5a4abf,color:#fff
    style D fill:#27ae60,stroke:#1a7a42,color:#fff
```

### How It Works

1. Open `intake-app.html` in a browser
2. Answer the assessment questions
3. Get your startup stage (0-4) and recommended focus areas
4. Use the results to guide your first `/start` session

### Technical Details

- Self-contained: React is bundled inline, no CDN or npm required
- Single file: Everything (HTML, CSS, JS) in one `.html` file
- Offline-capable: Works without an internet connection

## index.html and hosting

`index.html` is the home page that lists the four tools. It carries the same notice and one-time acknowledgment as the tools, so a person who has accepted it once is not asked again on the same site. Each tool has an "All tools" link back to it. The home page links to the [Access To hub](https://dougdevitre.org/), where the skill's install steps are.

The site is online at <https://business.dougdevitre.org>.

`vercel.json` at the repo root serves this folder as a static site: no build step, clean addresses (`/runway-calculator`), and security headers. The headers allow only what the tools use. Scripts and styles must be inside the page, no page may load anything from another site, and no other site may show these pages in a frame.

To preview the folder on your computer, open `index.html` in a browser. The links between pages work from the file system too.
