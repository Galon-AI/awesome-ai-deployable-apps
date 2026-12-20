# Awesome AI-deployable apps [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-D9B65C)](LICENSE) [![Works with Claude | ChatGPT | Cursor | VS Code](https://img.shields.io/badge/works%20with-Claude%20%7C%20ChatGPT%20%7C%20Cursor%20%7C%20VS%20Code-1A1812)](https://cloud.galon.ai/mcp) [![MCP](https://img.shields.io/badge/MCP-server-D9B65C)](https://cloud.galon.ai/mcp.md) [![Start free](https://img.shields.io/badge/start-free-1A1812)](https://cloud.galon.ai/cloud/signup)

> Open-source templates that any AI coding assistant can build and put online for you, in one request.

**Your AI deploys for you.** Every entry here builds to a plain folder of files (or a single function), so an assistant such as Claude, ChatGPT, Cursor, VS Code or Codex can build it and deploy it without you touching a server. The simplest path we know: connect your AI to the [Galon MCP server](https://github.com/Galon-AI/galon-mcp#readme) and ask *"Build this and deploy it on Galon."* Any host that accepts a static folder works too.

Each line gives the build command, the folder to deploy and the license, so your AI does not have to guess.

## Contents

- [How to use this list](#how-to-use-this-list)
- [Static sites and blogs](#static-sites-and-blogs)
- [Documentation](#documentation)
- [Apps and dashboards](#apps-and-dashboards)
- [Tools](#tools)
- [Slides](#slides)
- [Games and interactive stories](#games-and-interactive-stories)
- [Functions and APIs](#functions-and-apis)
- [Starters made for AI deployment](#starters-made-for-ai-deployment)

## How to use this list

1. Clone or generate the template.
2. Open it in your AI assistant.
3. Ask: *"Install, build, and deploy the output folder. Give me the link."*

## Static sites and blogs

- [Astro](https://github.com/withastro/astro) - Web framework for content-driven websites. Build with `npm run build`, deploy `dist` (MIT).
- [AstroPaper](https://github.com/satnaing/astro-paper) - Minimal, accessible and SEO-friendly blog theme for Astro. Build with `npm run build`, deploy `dist` (MIT).
- [AstroWind](https://github.com/arthelokyo/astrowind) - Astro and Tailwind CSS template for websites and landing pages. Build with `npm run build`, deploy `dist` (MIT).
- [Eleventy Base Blog](https://github.com/11ty/eleventy-base-blog) - Blog starter for the Eleventy static site generator. Build with `npm run build`, deploy `_site` (MIT).
- [Gatsby Starter Blog](https://github.com/gatsbyjs/gatsby-starter-blog) - Gatsby starter for a Markdown blog. Build with `npm run build`, deploy `public` (0BSD).
- [Hexo](https://github.com/hexojs/hexo) - Fast and simple blog framework powered by Node.js. Build with `npx hexo generate`, deploy `public` (MIT).
- [HTML5 Boilerplate](https://github.com/h5bp/html5-boilerplate) - Front-end template for fast, robust and adaptable web apps or sites. Build with `npm run build`, deploy `dist` (MIT).
- [Hugo](https://github.com/gohugoio/hugo) - Fast static site generator in a single binary. Build with `hugo`, deploy `public` (Apache-2.0).
- [Hugo PaperMod](https://github.com/adityatelange/hugo-PaperMod) - Fast, clean and responsive Hugo theme for blogs. Build with `hugo`, deploy `public` (MIT).
- [Jekyll Minima](https://github.com/jekyll/minima) - Default Jekyll theme for writers. Build with `bundle exec jekyll build`, deploy `_site` (MIT).
- [Lume](https://github.com/lumeland/lume) - Fast and flexible static site generator for Deno. Build with `deno task build`, deploy `_site` (MIT).
- [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes) - Jekyll theme for personal sites, blogs and project documentation. Build with `bundle exec jekyll build`, deploy `_site` (MIT).
- [Next.js](https://github.com/vercel/next.js) - React framework that builds a static site with `output: 'export'`. Build with `npm run build`, deploy `out` (MIT).
- [Nuxt](https://github.com/nuxt/nuxt) - Vue framework that prerenders a static site. Build with `npx nuxi generate`, deploy `.output/public` (MIT).
- [Pelican](https://github.com/getpelican/pelican) - Static site generator in Python for Markdown and reStructuredText. Build with `pelican content`, deploy `output` (AGPL-3.0).
- [SvelteKit](https://github.com/sveltejs/kit) - Svelte application framework that builds a folder with the static adapter. Build with `npm run build`, deploy `build` (MIT).
- [Tailwind Next.js Starter Blog](https://github.com/timlrx/tailwind-nextjs-starter-blog) - Next.js and Tailwind CSS blog starter with a static export. Build with `EXPORT=1 UNOPTIMIZED=1 yarn build`, deploy `out` (MIT).
- [Vite](https://github.com/vitejs/vite) - Front-end tooling with React, Vue, Svelte and vanilla templates. Build with `npm run build`, deploy `dist` (MIT).
- [Zola](https://github.com/getzola/zola) - Static site generator in a single binary with everything built in. Build with `zola build`, deploy `public` (EUPL-1.2).

## Documentation

- [Docsify](https://github.com/docsifyjs/docsify) - Documentation site that renders Markdown in the browser. No build step, deploy the folder with `index.html` (MIT).
- [Docusaurus](https://github.com/meta/docusaurus) - Documentation websites built with React. Build with `npm run build`, deploy `build` (MIT).
- [HonKit](https://github.com/honkit/honkit) - Books and documentation from Markdown, a fork of the legacy GitBook. Build with `npx honkit build`, deploy `_book` (Apache-2.0).
- [Material for MkDocs](https://github.com/squidfunk/mkdocs-material) - Documentation in Markdown with a Material Design theme. Build with `mkdocs build`, deploy `site` (MIT).
- [mdBook](https://github.com/rust-lang/mdBook) - Books from Markdown files, written in Rust. Build with `mdbook build`, deploy `book` (MPL-2.0).
- [Nextra](https://github.com/shuding/nextra) - Documentation and blog sites on Next.js. Build with `npm run build` and `output: 'export'`, deploy `out` (MIT).
- [Quarto](https://github.com/quarto-dev/quarto-cli) - Websites, books and blogs from Markdown and notebooks. Build with `quarto render`, deploy `_site` (MIT).
- [Redoc](https://github.com/Redocly/redoc) - API reference documentation from an OpenAPI description. Build with `npx @redocly/cli build-docs openapi.yaml -o dist/index.html`, deploy `dist` (MIT).
- [Scalar](https://github.com/scalar/scalar) - Interactive API reference from an OpenAPI document, as one HTML page. No build step, deploy the folder with `index.html` (MIT).
- [Sphinx](https://github.com/sphinx-doc/sphinx) - Documentation generator for Python and other projects. Build with `sphinx-build -b html docs build/html`, deploy `build/html` (BSD-2-Clause).
- [Starlight](https://github.com/withastro/starlight) - Documentation sites on Astro. Build with `npm run build`, deploy `dist` (MIT).
- [Swagger UI](https://github.com/swagger-api/swagger-ui) - API documentation from an OpenAPI document, as static HTML, JavaScript and CSS. No build step, deploy its `dist` folder pointed at your document (Apache-2.0).
- [TypeDoc](https://github.com/TypeStrong/typedoc) - Documentation generator for TypeScript projects. Build with `npx typedoc`, deploy `docs` (Apache-2.0).
- [VitePress](https://github.com/vuejs/vitepress) - Vite and Vue powered documentation. Build with `npx vitepress build docs`, deploy `docs/.vitepress/dist` (MIT).

## Apps and dashboards

- [cState](https://github.com/cstate/cstate) - Static status page built on Hugo. Build with `hugo`, deploy `public` (MIT).
- [Dashy](https://github.com/Lissy93/dashy) - Dashboard for your apps and services, configured in YAML. Build with `yarn build`, deploy `dist` (MIT).
- [Datasette Lite](https://github.com/simonw/datasette-lite) - Datasette running in the browser with WebAssembly. No build step, deploy the folder with `index.html` (Apache-2.0).
- [Evidence](https://github.com/evidence-dev/evidence) - Data reports as code in SQL and Markdown. Create with `evidence init`, deploy the static site it generates (MIT).
- [Homer](https://github.com/homer-dashboard/homer) - Static home page for your services, configured in YAML. Build with `pnpm build`, deploy `dist` (Apache-2.0).
- [JupyterLite](https://github.com/jupyterlite/jupyterlite) - JupyterLab running entirely in the browser. Build with `jupyter lite build`, deploy `_output` (BSD-3-Clause).
- [marimo](https://github.com/marimo-team/marimo) - Reactive Python notebooks that export to WebAssembly. Build with `marimo export html-wasm notebook.py -o dist`, deploy `dist` (Apache-2.0).
- [Observable Framework](https://github.com/observablehq/framework) - Static site generator for data apps, dashboards and reports. Build with `npm run build`, deploy `dist` (ISC).
- [ReMynd](https://remyndai.com) - macOS desktop app that gives your computer local photographic memory for you and your AI agents. Captures focused windows and runs local audio transcription on your Mac, stored on your computer by default.
- [stlite](https://github.com/whitphx/stlite) - Streamlit apps running in the browser with Pyodide. No build step, deploy the folder with `index.html` (Apache-2.0).

## Tools

- [CyberChef](https://github.com/gchq/CyberChef) - Web app for encoding, encryption, compression and data analysis. Build with `npm run build`, deploy `build/prod` (Apache-2.0).
- [draw.io](https://github.com/jgraph/drawio) - Client-side diagram editor. No build step, deploy `src/main/webapp` (Apache-2.0).
- [Excalidraw](https://github.com/excalidraw/excalidraw) - Virtual whiteboard for hand-drawn style diagrams. Build with `yarn build`, deploy `excalidraw-app/build` (MIT).
- [IT Tools](https://github.com/CorentinTh/it-tools) - Handy online tools for developers. Build with `pnpm build`, deploy `dist` (GPL-3.0).
- [Mermaid Live Editor](https://github.com/mermaid-js/mermaid-live-editor) - Edit, preview and share Mermaid diagrams. Build with `pnpm build`, deploy `docs` (MIT).
- [TiddlyWiki](https://github.com/TiddlyWiki/TiddlyWiki5) - Non-linear personal notebook in a single HTML file. Build with `npx tiddlywiki mywiki --build index`, deploy `mywiki/output` (BSD-3-Clause).

## Slides

- [impress.js](https://github.com/impress/impress.js) - Presentation framework based on CSS3 transforms and transitions. No build step, deploy the folder with `index.html` (MIT).
- [Marp CLI](https://github.com/marp-team/marp-cli) - Slide decks from Markdown. Build with `npx @marp-team/marp-cli slides.md -o dist/index.html`, deploy `dist` (MIT).
- [reveal.js](https://github.com/hakimel/reveal.js) - HTML presentation framework. No build step, deploy the folder with `index.html` and `dist` (MIT).
- [Slidev](https://github.com/slidevjs/slidev) - Slides for developers, written in Markdown. Build with `npx slidev build`, deploy `dist` (MIT).

## Games and interactive stories

- [Excalibur](https://github.com/excaliburjs/Excalibur) - TypeScript 2D game engine for the web. Build with `npm run build` in a Vite project, deploy `dist` (BSD-2-Clause).
- [Godot](https://github.com/godotengine/godot) - Game engine with a Web export. Export for Web without thread support, deploy the export folder (MIT).
- [KAPLAY](https://github.com/kaplayjs/kaplay) - JavaScript game library, started with `npx create-kaplay`. Build with `npm run build`, deploy `dist` (MIT).
- [Phaser Vite template](https://github.com/phaserjs/template-vite) - Phaser 3 game template bundled with Vite. Build with `npm run build`, deploy `dist` (MIT).
- [Twine](https://github.com/klembot/twinejs) - Tool for interactive, non-linear stories. Publish the story to a file, rename it `index.html` and deploy its folder (GPL-3.0).

## Functions and APIs

- [galon-templates/function-hello](https://github.com/Galon-AI/galon-templates/tree/main/function-hello) - JavaScript ES module with a `fetch` handler, at its own HTTPS address. Ask your AI, or run `node deploy.mjs` (MIT).
- [galon-templates/search-index](https://github.com/Galon-AI/galon-templates/tree/main/search-index) - Full-text search index of your own records. Ask your AI, or run `node search.mjs` (MIT).
- [galon-templates/send-email](https://github.com/Galon-AI/galon-templates/tree/main/send-email) - One transactional email from your domain. Ask your AI, or run `node send.mjs` (MIT).
- [Hono](https://github.com/honojs/hono) - Web framework on Web Standards whose app is a single `fetch` handler. Deploy it as one function (MIT).
- [itty-router](https://github.com/kwhitley/itty-router) - Tiny router for `fetch` handlers. Deploy it as one function (MIT).

## Starters made for AI deployment

- [Galon-AI/galon-mcp](https://github.com/Galon-AI/galon-mcp) - Connect Claude, ChatGPT, Cursor, VS Code and 20 other assistants.
- [Galon-AI/galon-templates](https://github.com/Galon-AI/galon-templates) - Static site, function, email and search index, each with the sentence to paste in your AI.

---

Contributions are welcome: read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md). Maintained by [Galon](https://galon.ai). Contact: contact@galon.ai.
