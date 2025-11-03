## Purpose
This repository is a small, static, multi-page portfolio site (Portuguese). These instructions help an AI coding agent edit and extend the site safely and productively.

## Big picture
- Type: Static HTML + CSS (no build tools, no server-side code). Primary pages: `index.html`, `sobre.html`, `projetos.html`, `contato.html`.
- Styles: canonical stylesheet located at `css/style.css`. Note: there's a duplicate `style.css` at repo root — prefer `css/style.css` and avoid editing the duplicate to prevent drift.

## Key patterns & conventions
- Navigation: `.navbar` contains an unordered `.menu`. Active link uses class `ativo` (see `contato.html`).
- Buttons: reusable classes `.btn` and `.btn-secundario` (hover states and subtle transform).
- Project cards: `.card-container` wraps `.card` elements (flex, responsive wrapping).
- Forms: contact form in `contato.html` uses `form action="#" method="post"` (no backend). If wiring to a real endpoint, replace the `action` attribute with the external POST URL or implement client-side XHR/fetch.

## Files to inspect when making changes
- `index.html` — home content and header/footer examples.
- `contato.html` — contact form and `.ativo` nav usage.
- `projetos.html` — project card layout examples using `.card` and `.card-container`.
- `css/style.css` — primary stylesheet (selectors: `.navbar`, `.menu a`, `.btn`, `.card`, `form`, responsive @media rules).

## Editing guidance (concrete examples)
- To add a new page: create `newpage.html` in the repo root, include the same header/nav markup (copy from `index.html`) and add the page link to each `.menu` item in the header on every page.
- To mark the nav item as active, add `class="ativo"` to the corresponding `<a>` element (see `contato.html`).
- To create a new project card, copy an existing `.card` structure from `projetos.html` and place inside `.card-container` — the layout is responsive and will stack on small screens.
- To enable a real contact endpoint: replace `<form action="#" method="post">` with the service URL (e.g., Formspree) or add client JS that submits JSON via fetch to the chosen API.

## Local preview & developer workflow
- No build step. Edit files directly and preview in a static server. Recommended quick options:
  - VS Code Live Server extension (preferred for iterative work).
  - PowerShell: `python -m http.server 8000` (run from repo root) then open http://localhost:8000

## Things to watch for / common pitfalls
- Duplicate CSS: there is an identical `style.css` in the repo root and `css/style.css`. Prefer `css/style.css`. If you delete or rename the duplicate, ensure all `<link>` references still point to the correct path.
- Asset names: verify image filenames used in HTML (e.g., `foto-perfil.jpg.jpeg` appears in `index.html`) — confirm the real file name and extension to avoid broken images.
- Language/content: text and file names are in Portuguese — preserve language and tone when editing copy.

## When to ask for help
- If a change requires adding server-side logic or a build step (npm, bundler, backend), request clarification — this repo currently has no such tooling.

If anything in these notes is unclear or you want examples expanded (e.g., a canonical header include pattern or a minimal client-side form POST), tell me which part to expand.
