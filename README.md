# NextBook

**NextBook** is a Next.js based static documentation/book generator featuring markdown/MDX content, customizable table of contents, dark mode, copy-to-clipboard and SEO-ready output. It’s a small, battle-tested project for authors who want to manage docs as code.

## 🚀 Highlights

- MDX-powered documentation in `content/`
- Config-driven navigation from `config/config.json`
- Built with Next.js, React, Tailwind CSS
- Auto content mapping for part/page routes (`pages/[part]/[page].jsx`)
- Reduces boilerplate for docs websites and books
- Sitemap and robots management via `next-sitemap`
- Fast client navigation, static exports, and robust SSR support

## 📁 Project Structure

- `content/` - markdown/MDX pages split into sections
  - `intro`, `nextbook`, `reference`, etc.
- `components/` - UI building blocks (sidebar, navbar, syntax highlighting, etc.)
- `config/config.json` - app metadata, navbar items, TOC, i18n text
- `layouts/` - `global.jsx`, cross-page data and `document.jsx`
- `pages/` - Next.js routes including dynamic docs route
- `public/` - static assets and `manifest.json`
- `styles/` - CSS/Tailwind styles
- `utils/mdxUtils.js` - content folder mapping + codeblock metadata plugin

## ⚙️ Quick Start

1. Clone:

```bash
git clone https://github.com/amiroff/NextBook.git
cd NextBook
```

2. Install dependencies:

```bash
npm install
```

3. Run development server:

```bash
npm run dev
```

4. Open in browser:

- `http://localhost:3000`

## 🧩 Scripts

- `npm run dev` - Next.js Dev Server
- `npm run dev:debug` - Dev with Node inspector
- `npm run dev:watch` - Hot reload on `content/` changes
- `npm run lint` - ESLint
- `npm run build` - Next production build
- `npm run postbuild` - `next-sitemap` generation (built automatically after `build`)
- `npm run start` - Start built Next app
- `npm run export` - Static export using `next export`

## 🛠️ Content Authoring

- Create new page files under `content/{section}/{page}.md` or `.mdx`
- Front-matter fields supported:
  - `part`, `title`, `description`, `tags`, `updated`, etc.
- NextBook features:
  - in-page dynamic ToC + scrollspy
  - theme toggle (dark/light with keyboard shortcut `T`)
  - previous/next page navigation
  - copy link per heading + copy code to clipboard
  - fenced code block metadata for title, line highlight, etc.

## 🌐 Routing & TOC

- Static routing via `pages/[part]/[page].jsx`
- `config/config.json.toc` declares navigation structure
- `utils/mdxUtils.contentFolders` and `contentMapping` auto-build doc tree

## 🧪 Remark/(Rehype) plugins

- `remark-gfm`, `remark-slug`, `remark-external-links`, `remark-emoji`, `remark-containers`, etc.
- `rehypeMetaAsProps` plugin in `utils/mdxUtils.js` sets code block properties from metadata

## 📦 Deployment

- Deploy as a static site with `npm run build && npm run export`
- Or deploy as Next.js app with `npm run build && npm run start`
- `next-sitemap` used to generate `sitemap.xml` and `{site}/robots.txt` in `public/`
- Recommended: Vercel + Git-based workflow

## 🛡️ Quality

- Linted with `eslint` and `eslint-config-next`
- Uses `prettier` a dependency for consistent formatting

## ♻️ Customization

- Change theme defaults, text, and menu in `config/config.json`
- Add new modules in `components/` and hook into `layouts/global.jsx`
- Use any MDX component style in `components/mdx-components.jsx`

## 📘 Existing docs in `content/`

- `intro/index.md`
- `nextbook/getting-started.md`
- `nextbook/settings.md`
- `nextbook/page-metadata.md`
- `nextbook/in-progress-features.md`
- `reference/markdown.mdx`
- `reference/fencedcode.md`
- `reference/using-mdx.mdx`

## 🧑‍💻 Contributing

- Fork → branch → PR
- Update docs in `content/` and/or this `README.md`
- Run `npm run lint` before commit

## 📝 License

- MIT (see `LICENSE`)
