# standardagentspec.com

Standard Agent Specification website - documentation for the Standard Agent Specification.

## Stack

- Astro v5, TypeScript
- Tailwind CSS v4
- React 19 (islands for interactive components)
- Cloudflare Pages (deploy via `wrangler pages deploy dist`)

## Commands

```bash
pnpm dev      # Start dev server
pnpm build    # Build for production (static)
pnpm preview  # Preview production build
pnpm deploy   # Deploy to Cloudflare Pages, then rebuild standardagents.ai
pnpm test     # Build, then check the built site in dist/ (tests/site.test.mjs)
```

`pnpm deploy` then calls the standardagents.ai deploy hook in `STANDARDAGENTS_AI_DEPLOY_HOOK`, because that site copies this site's `llms-full.txt` at build time. Without the variable, the step prints a notice and the deploy still succeeds.

`pnpm dev` and `pnpm build` clear Astro's generated caches first. This avoids stale content-store warnings in long-lived worktrees when content files are renamed or moved.

## Architecture

### Content Collections

Markdown files in `content/` are loaded via Astro's Content Layer API. Version folders (e.g., `0.1.0/`) contain grouped documentation.

```
content/
├── 0.1.0/            # published and immutable — do not edit
└── 0.2.0/            # current version ("sides are backings")
    ├── getting-started/
    │   └── examples.md
    ├── specification/
    │   ├── providers.md
    │   ├── models.md
    │   ├── tools.md
    │   ├── effects.md
    │   ├── prompts.md
    │   ├── handlers.md      # new in 0.2.0
    │   ├── agents.md
    │   ├── subagents.md     # new in 0.2.0
    │   ├── threads.md
    │   ├── threads/
    │   │   ├── messages.md
    │   │   ├── filesystem.md
    │   │   ├── code-execution.md
    │   │   ├── execution-state.md
    │   │   ├── decisions.md
    │   │   ├── endpoints.md
    │   │   └── client-api.md
    │   ├── mcp-servers.md
    │   ├── hooks.md
    │   └── type-registry.md
    ├── infrastructure/
    │   ├── providers.md
    │   └── runtime.md
    └── distribution/
        └── packaging.md
```

The homepage at `/` is the Overview of every current version and lives in
`src/data/home.md`, outside the version folders. Only specification pages are
versioned. Archived versions keep their own Overview. Homepage, Runtimes, and
Community links to specification pages use `/latest/` in an HTML `href`, which
resolves to the latest version at build time. The Community page at `/community`, which includes
governance, lives in `src/data/community.md`, and every version's navigation links to it.

The Runtimes page at `/runtimes` lives in `src/data/runtimes.md`, and every
version's navigation links to it. It lists the runtimes that implement the
specification, and it explains how to submit one. A reader submits through
Discord, where a maintainer opens the pull request, or by pull request when the
reader has access to the repository. Keep the Discord route while the
repository is private, so the page never depends on repository access. Each runtime
is one card in the `runtime-list`, in alphabetical order, and the dashed
`is-open` card stays last to show that the list is expected to grow. Each card
starts with the runtime's square logo in a `runtime-logo` element, 40 pixels
wide. Inline the mark as an SVG that uses `currentColor`, so it follows the
theme. The open card shows a dashed placeholder in the same position. Keep each
entry factual and neutral: the specification is independently governed, so the
page does not rank, endorse, or certify a runtime.

The Recommended Models page at `/models` is built by `src/pages/models.astro`
from the JSON block under `## Data` in `src/data/models.md`, and every
version's navigation links to it. That file is the single source: `/models.md`
serves it as written, and `agents current-models` prints it for coding agents.
The data block holds `updated`, `categories`, `recommendations` (at most one
per category, each with its provider, model ID, price, modalities, and
alternatives), and the wider `models` catalog. A category with no
recommendation shows a dashed "No pick yet" card. `src/lib/models.ts` reads the
block, and a malformed block fails the build.

The model scout, an agent in the `agent.standardagentbuilder.com` project,
proposes changes to this file by pull request. Its gateway accepts the ten
category IDs that `tests/site.test.mjs` lists, in that order, and it rejects a
proposal that changes the `categories` block. To add, rename, or remove a
category, change the gateway's list, the test's list, and the guide together.
Keep the table under "Recommended models" in step with `recommendations`,
because the gateway and the test both require every recommended model ID to
appear there.

Older version folders are archived, immutable content. Edit only the current
version's folder; the version selector and `llms.txt` derive the latest
version automatically from the folder names.

Do not add per-version changelog pages. Document behavior in the relevant
specification pages.

Keep specification contracts provider- and runtime-neutral. Application logging
is an implementation concern; document Standard Agents Builder logging and provider-native
conversion examples in their own package documentation, not this specification.

### Source Structure

```
src/
├── components/
│   ├── Header.tsx         # React island (mobile menu, version selector, theme)
│   ├── Sidebar.astro      # Static navigation, fixed to the viewport's left edge
│   ├── TableOfContents.astro # Floating "On this page" card
│   ├── DocColumn.astro    # Body column of a documentation page
│   ├── AgentStory.tsx     # Canvas story on the homepage
│   ├── PageActions.astro  # Latest-version doc actions (copy/view markdown)
│   ├── LogoMark.astro     # Icon-only SVG
│   └── mdx/
│       └── Callout.astro  # Tip/Note/Warning callouts
├── layouts/
│   ├── BaseLayout.astro   # Main HTML layout with theme script
│   └── DocLayout.astro    # Header, sidebar, contents card, and footer around a page
├── diagrams/              # Inline SVG diagrams for documentation pages
├── lib/
│   ├── content.ts         # Navigation helpers using getCollection
│   ├── nav-icons.ts       # Sidebar group icons
│   ├── file-viewer-client.js      # Small script that file viewers inline
│   ├── rehype-file-viewers.mjs    # Builds file viewers from code fences
│   ├── rehype-inline-diagrams.mjs # Inlines src/diagrams files at build time
│   ├── latest-redirects.mjs       # Adds the /latest/ redirects to dist/_redirects
│   ├── models.ts                  # Reads the data block of the models guide
│   ├── share-images.ts            # Pages with a share image, their titles and sections
│   ├── share-image-render.ts      # Lays out and renders one share image
│   └── remark-faux-threads.mjs    # Renders ```thread fences as static threads
├── pages/
│   ├── index.astro                    # Homepage, rendered from src/data/home.md
│   ├── index.md.ts                    # Homepage raw markdown
│   ├── community.astro                # Community page, rendered from src/data/community.md
│   ├── community.md.ts                # Community raw markdown
│   ├── runtimes.astro                 # Runtimes page, rendered from src/data/runtimes.md
│   ├── runtimes.md.ts                 # Runtimes raw markdown
│   ├── [...slug].md.ts                # Raw markdown endpoint
│   ├── llms.txt.ts                    # Latest-version markdown doc index for LLMs
│   ├── llms-full.txt.ts               # Every latest-version page in one markdown file
│   ├── robots.txt.ts                  # robots.txt, which names the sitemap
│   ├── og.png.ts                      # Default share image, rendered from src/assets/og.svg
│   ├── og/[...image].png.ts           # Share image of each page (src/lib/share-images.ts)
│   ├── dev/[preview].astro            # Dev-only gallery of share images at /dev/share-images
│   ├── 404.astro                      # Page for unknown URLs, served with status 404
│   ├── models.astro                   # Recommended Models page, built from the data block in src/data/models.md
│   ├── models.md.ts                   # Live curated models markdown endpoint
│   ├── api/navigation/[version].json.ts
│   └── [version]/
│       ├── index.astro                # Redirect to default page
│       └── [...slug].astro            # Dynamic doc pages
├── data/
│   ├── home.md             # Version-independent homepage content
│   ├── community.md        # Version-independent community and governance content
│   ├── runtimes.md         # Version-independent list of runtimes and how to submit one
│   └── models.md           # Curated live model guidance consumed by /models.md
├── styles/
│   └── global.css         # Tailwind + prose styles
└── content.config.ts      # Content collections definition
```

### Diagrams, File Viewers, and Faux Threads

Each section of the Examples page shows a prompt box, then a diagram, then a file
viewer, then its write-up. The prompt box is an `<aside class="agent-prompt">` in
Markdown. It holds a request that a person might give a coding agent to produce
the example. The page's raw Markdown endpoint keeps every code block and file path.
Without script, every link still jumps to its file and every file stays readable.

- **Diagrams:** `<figure data-diagram="name" aria-label="..."></figure>` in
  Markdown inlines `src/diagrams/name.html` through
  `src/lib/rehype-inline-diagrams.mjs`. A missing file fails the build. The
  `aria-label` is the diagram's description, and the raw Markdown keeps it. Each
  file defines its nodes once in `<defs>`, and its wide and narrow layouts place
  them. Use flat `.dg-*` classes in `global.css`, because Firefox does not match
  descendant selectors inside `<use>` clones. See the comment in
  `src/diagrams/issue-triage.html` for links to files.
- **File viewers:** `<div data-file-viewer>` around a section's fences builds one
  viewer through `src/lib/rehype-file-viewers.mjs`. Each code fence must start with
  a comment that names its path. A viewer holds every file its section needs to run
  and no other file, so a file may repeat across viewers. A section's links open
  files only in that section's viewer. A file in a folder outside `agents/`, such
  as a CI workflow, has its own group in the tree. A YAML fence names its path with a
  `#` comment. A file with no folder, such as `package.json`, sits at the tree's top
  level.
  Its client code is `src/lib/file-viewer-client.js`, and it must stay small and
  free of dependencies.
- **File links:** a Markdown link such as
  ``[`sessionStop`](agents/agents/issue_triage.ts#sessionStop)`` opens that file in
  the section's viewer and highlights the definition. A diagram node does the same
  with `data-file` and `data-mark`. A link to an unknown file or definition fails
  the build. Link only what a file declares. A default, a runtime status, or an
  injected tool stays static, even when a related line exists.
- **Faux threads:** a ` ```thread ` fence renders as an illustration of a
  conversation through `src/lib/remark-faux-threads.mjs`, which documents the line
  format. Inside a viewer, the thread is the first view and the default. A thread
  must show only behavior the specification defines. It reads as a conversation:
  a person's bubble, the model's text, one quiet line for each tool call or pause,
  and a row that opens a child thread. A message from a side that no person backs,
  or from a handler or an effect, shows its sender's name. A tool line aligns with
  the side that made the call, and a `tool b` line marks a call from side B. A child thread is its own view under Thread
  in the viewer, and the raw Markdown keeps it inside its parent's fence. The
  diagram and write-up explain rules and runtime behavior, so a thread has no such
  notes. A tool line's arguments and result stay behind a native disclosure.

The specification does not define a folder layout. The viewers show Standard Agents Builder's
layout with the `agents/` folder as their root, and one sentence in the page's
introduction says so. Code comments and file links keep the full path. Keep these
visuals free of captions, tags, and other meta notes.

Astro's content layer caches rendered Markdown. Restart `pnpm dev` after you edit
a diagram file, a plugin, or the viewer's client code.

### React Islands

The client-side React islands are:

- `Header.tsx` (`client:load`) for the mobile menu, version dropdown, and theme
  toggle.
- `AgentStory.tsx` (`client:visible`) for the canvas story on the homepage,
  placed at the `data-agent-story` marker in `src/data/home.md`. Its scene code lives in `src/story/` and was
  ported from `standardagentbuilder.com`, using this site's fonts and colors.

All other components are static Astro components rendered at build time.

### Client-side Navigation

The site stays fully static. `ClientRouter` in `BaseLayout.astro` swaps pages without
a document load, and it prefetches links on hover. Pages swap with no animation.

- The inline head script in `BaseLayout.astro` runs once and stays in place.
- That script carries the theme class, sidebar scroll position, and scroll
  behavior across swaps, because a swap replaces the attributes on `<html>`.
- Page scripts use `onPage(key, setup)` from `src/lib/page-lifecycle.ts`. The setup
  runs on every page view. It returns a cleanup function for anything attached to
  `document` or `window`. A bundled script runs only once, so do not put page setup at
  the top level of a script.
- Islands mount again with new props after each swap, and their effects must clean up.
- A file viewer's inline scripts use `data-astro-rerun`. The router handles viewer
  links as hash links, so it owns their history entries. The viewer restores the
  scroll position after the router's hash scroll.
- Links to non-HTML routes load normally, because the router falls back to a document
  load for them. Link to a page with `ClientRouter`, and avoid the redirect page at
  `/{version}`, which forces a document load.

### Search, Sharing, and Unknown URLs

`site` in `astro.config.mjs` is the canonical origin, `https://standardagentspec.org`.
Build every absolute URL from it, and never write the domain in a page or endpoint.
`tests/site.test.mjs` checks the rules in this section against the built site.

- **Current version:** `src/data/home.md` states the current version with the
  `{latestVersion}` token. `resolveLatestLinks` in `src/lib/content.ts` replaces
  it, together with the `/latest/` links, in the page and in its raw Markdown.
- **Example versions:** an example package in the current version's pages uses a
  version such as `0.3.1`. Never use `1.0.0`, because a reader can take it for
  the specification's version.
- **`/latest/` URLs:** `src/lib/latest-redirects.mjs` appends Cloudflare Pages
  rules to `dist/_redirects` at build time. They send `/latest/*` to the latest
  version's pages and `/latest` to the homepage. Fixed redirects stay in
  `public/_redirects`.
- **404 page:** `src/pages/404.astro` builds `dist/404.html`. Cloudflare Pages
  serves it with status 404 for an unknown URL. Without that file, Pages serves the
  homepage with status 200.
- **Crawling:** `src/pages/robots.txt.ts` serves `robots.txt`, and
  `@astrojs/sitemap` writes `sitemap-index.xml`. `public/_redirects` serves that index at `/sitemap.xml` with status 200.
  The sitemap leaves out the 404
  page and the `/{version}` redirect pages.
- **Share tags:** `BaseLayout.astro` writes the Open Graph and Twitter tags for
  every page. Its `noindex` prop marks a page that is not content.
- **Share images:** every specification page in every version, the homepage,
  Community, Runtimes, and Recommended Models has its own 1200 by 630 image at
  `/og/{page path}.png` (`/og/index.png` for the homepage).
  `src/lib/share-images.ts` lists the pages with each title and section, and
  `BaseLayout.astro` looks up the entry for its page.
  `src/pages/og/[...image].png.ts` renders each image at build time through
  `src/lib/share-image-render.ts`: Satori lays out the image and draws its text
  as outlines, and sharp rasterizes it. The fonts come from the `@fontsource`
  packages, so the result does not depend on the build machine's fonts. A title
  wraps to at most three balanced lines and then shrinks. A title that cannot
  fit fails the build. A page without an entry, such as the 404 page, uses
  `/og.png`, which `src/pages/og.png.ts` renders from `src/assets/og.svg`. Keep
  the size in the tags equal to the images' size. In `pnpm dev`,
  `/dev/share-images` shows every image; the build does not ship that page.
- **Email addresses:** `BaseLayout.astro` wraps the body in Cloudflare's
  `<!--email_off-->` comments, so a code sample shows `user@example.com`
  unchanged while the zone's email obfuscation is on.

- **Structured data:** `src/components/StructuredData.astro` emits one JSON-LD
  graph on each indexable page. It includes WebSite, Organization, CreativeWork,
  and WebPage nodes. Pages other than the homepage include a BreadcrumbList.
  The organization ID is `https://standardagents.ai/#organization` on both sites.
  The latest specification ID is `https://standardagentspec.org/#specification`.
  Archived specifications use `/{version}/#specification` on this site's origin.
  Versions and `hasPart` pages come from the content collection.
  Versioned WebPage nodes belong to their version's CreativeWork.
  Unversioned guides belong to the WebSite.
  `tests/structured-data.test.mjs` parses the built pages during `pnpm test`.

### Theme System

Dark/light mode is handled via inline script in BaseLayout (no React context):
- Theme preference stored in localStorage
- `html.dark` class toggles styles
- `window.toggleTheme()` and `window.getTheme()` exposed globally

### Adding New Pages

1. Create markdown file in `content/{version}/{group}/`
2. First `# Heading` becomes the page title.
3. File automatically available at `/{version}/{group}/{slug}`

Navigation order is controlled by the `NAV_ORDER` constant in `src/lib/content.ts`.

### Subagent Documentation Scope

As of 0.2.0, subagent behavior lives on the dedicated
[Subagents](content/0.2.0/specification/subagents.md) page (a subagent is any
agent composed as a child via a side-declared relationship). Supporting docs:

- `specification/agents.md` — sides/backings, definition-time errors, human-in-the-loop composition, `parentHooks`
- `specification/subagents.md` — `SubagentRelationship`, ownership, lifecycle doctrine, lifecycle tools (`subagents`, `subagent_create`, `subagent_message`)
- `specification/handlers.md` — handler-backed sides and their child access
- `specification/threads.md` — thread hierarchy, queue, termination; `notifyParent` / `setStatus` / `stopSession`
- `infrastructure/runtime.md` — execution/copying semantics

When subagent behavior changes, update each of these together.

### Packability and Runtime Portability

A packed Standard Agent is an ordinary, shareable package, not a privileged
client of a particular runtime. Required agent behavior must be expressible
through the specification and must work without private runtime RPCs, storage
schemas, bindings, undocumented events, product sidecars that replace runtime
behavior, or `_notPackableRuntimeContext`.

When a reusable agent needs a missing runtime capability, specify the
runtime-neutral primitive and its conformance requirements before a product
depends on an implementation. Keep optional runtime enhancements explicitly
capability-detected and preserve a conforming baseline when they are absent.
Update the implementation types/JSDoc, scaffolded project documentation, and
all affected public specification pages together.

### Callout Syntax

Use blockquote callouts in markdown:

```markdown
> Note: Regular information callout

> Tip: Helpful suggestion callout

> Warning: Important warning callout
```

These render as styled callout boxes via the Callout.astro component.
