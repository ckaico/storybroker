# StoryBroker

Point Claude at a film project folder and get a rights map, a readiness checklist for release, re-release or sale, and a package an entertainment attorney or a buyer can work from. Every right cites a document and a quote. Not legal advice and not a title opinion.

Install: `/plugin install storybroker --marketplace ckaico/storybroker`

One local MCP server on Node 20 or later. It reads the folder you open and writes only to `.storybroker/` inside it. It makes no network requests. The passages Claude reads go to the AI model you use, like anything else in the conversation. `dist/index.js` is built from `src/` in the main repository with `bun run build`.
