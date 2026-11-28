# Awesome AI-deployable apps

> Open-source templates that any AI coding assistant can build and put online for you, in one request.

**Your AI deploys for you.** Every entry here builds to a plain folder of files (or a single function), so an assistant such as Claude, ChatGPT, Cursor, VS Code or Codex can build it and deploy it without you touching a server. The simplest path we know: connect your AI to the [Galon MCP server](https://github.com/Galon-AI/galon-mcp) and ask *"Build this and deploy it on Galon."* Any host that accepts a static folder works too.

## Contents

- [How to use this list](#how-to-use-this-list)
- [Static sites and blogs](#static-sites-and-blogs)
- [Documentation](#documentation)
- [Apps and dashboards](#apps-and-dashboards)
- [Slides](#slides)
- [Functions and APIs](#functions-and-apis)
- [Starters made for AI deployment](#starters-made-for-ai-deployment)
- [Contributing](#contributing)

## How to use this list

1. Clone or generate the template.
2. Open it in your AI assistant.
3. Ask: *"Install, build, and deploy the output folder. Give me the link."*

The table gives the build command and the folder to deploy, so your AI does not have to guess.

## Static sites and blogs

| Template | Build | Deploy folder |
|---|---|---|
| [HTML5 Boilerplate](https://github.com/h5bp/html5-boilerplate) — a front-end starting point | `npm run build` | `dist` |
| [Astro](https://github.com/withastro/astro) — content-driven sites (`npm create astro@latest`) | `npm run build` | `dist` |
| [Vite](https://github.com/vitejs/vite) — React, Vue, Svelte, vanilla templates (`npm create vite@latest`) | `npm run build` | `dist` |
| [Eleventy base blog](https://github.com/11ty/eleventy-base-blog) — a blog starter | `npm run build` | `_site` |
| [Hugo](https://github.com/gohugoio/hugo) — a fast static site generator | `hugo` | `public` |
| [Jekyll Minima](https://github.com/jekyll/minima) — the default Jekyll theme | `bundle exec jekyll build` | `_site` |
| [SvelteKit](https://github.com/sveltejs/kit) with the static adapter | `npm run build` | `build` |

## Documentation

| Template | Build | Deploy folder |
|---|---|---|
| [Starlight](https://github.com/withastro/starlight) — documentation sites on Astro | `npm run build` | `dist` |
| [VitePress](https://github.com/vuejs/vitepress) — Vite and Vue powered docs | `npx vitepress build docs` | `docs/.vitepress/dist` |
| [Material for MkDocs](https://github.com/squidfunk/mkdocs-material) — documentation in Markdown | `mkdocs build` | `site` |

## Apps and dashboards

| Template | Build | Deploy folder |
|---|---|---|
| [Evidence](https://github.com/evidence-dev/evidence) — data reports as code | `npm run build` | `build` |

## Slides

| Template | Build | Deploy folder |
|---|---|---|
| [Slidev](https://github.com/slidevjs/slidev) — slides for developers | `npx slidev build` | `dist` |

## Functions and APIs

| Template | What it is | Deploy |
|---|---|---|
| [galon-templates/function-hello](https://github.com/Galon-AI/galon-templates/tree/main/function-hello) | A JavaScript ES module with a `fetch` handler, at its own HTTPS address | Ask your AI, or `node deploy.mjs` |
| [galon-templates/search-index](https://github.com/Galon-AI/galon-templates/tree/main/search-index) | A full-text search index of your own records | Ask your AI, or `node search.mjs` |
| [galon-templates/send-email](https://github.com/Galon-AI/galon-templates/tree/main/send-email) | One transactional email from your domain | Ask your AI, or `node send.mjs` |

## Starters made for AI deployment

- [Galon-AI/galon-templates](https://github.com/Galon-AI/galon-templates) — a static site, a function, an email, a search index; each with the sentence to paste in your AI.
- [Galon-AI/galon-mcp](https://github.com/Galon-AI/galon-mcp) — connect Claude, ChatGPT, Cursor, VS Code and 20 other assistants.

## Contributing

Add a template that (1) is open source, (2) builds to a folder of static files or a single function, and (3) gives its build command and output folder. One line per template, alphabetical inside a section. See [CONTRIBUTING.md](CONTRIBUTING.md).

---

Maintained by [Galon](https://galon.ai). Contact: contact@galon.ai.
