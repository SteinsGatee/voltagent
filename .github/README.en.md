<p><a href="https://github.com/VoltAgent/voltagent/pull/1648"><img src="fix.svg" width="816" alt="Before the fix hidden text from a comment is indexed; after it, only Before and after is left"></a></p>

# VoltAgent: HTML comments stay out of the knowledge base

[中文](README.md) · [Upstream repository](https://github.com/VoltAgent/voltagent) · [Upstream README](../README.md) · [PR #1648](https://github.com/VoltAgent/voltagent/pull/1648)

VoltAgent is a TypeScript framework for building AI agents. This is my fork, kept for one fix: when a web page was split up for a knowledge base, old text hidden in its comments was indexed too.

- **Upstream status**: [#1648](https://github.com/VoltAgent/voltagent/pull/1648) submitted, automatic checks pass, waiting for a maintainer (2026-12-31)
- **What changed**: [`html-chunker.ts`](../packages/rag/src/chunkers/html-chunker.ts) plus 5 tests · [See the diff](https://github.com/VoltAgent/voltagent/pull/1648/files)
- **Effect**: Knowledge bases that use `HtmlChunker` on web pages. Readers never see text in a comment, but the AI could quote it
- **Tests**: All 52 tests of the knowledge base package pass

## Why it failed

The old code deleted everything from a `<` to the next `>`. When a comment had a tag inside, it stopped at the first `>`, and the rest of the text and the closing `-->` stayed.

## Before and after

```html
<p>Before<!-- <strong>Old instructions</strong> --> and after</p>
```

| Before | After |
| :-- | :-- |
| `BeforeOld instructions --> and after` | `Before and after` |

## The fix

Comments, scripts, styles and tags are now handled in one pass, in the order they appear. Whichever comes first is skipped as a whole, so they no longer interfere with each other.

The tests cover the tricky cases: comments over several lines, comments that end in `--!>`, a `<script>` inside a comment, and a `<!--` that happens to appear in an attribute or a script.

## Try it

You need Node.js 20 or later. These commands install and test only what this fix touches, not the whole repository.

```sh
git clone --depth 1 https://github.com/SteinsGatee/voltagent
cd voltagent/packages/rag
npm install --workspaces=false --no-package-lock
npx vitest run html-chunker
```

## Branches in this fork

| Branch | Contents |
| :-- | :-- |
| `akuya` | The fix plus this page, shown by default |
| `fix-rag-html-comments` | The version sent upstream |
| `main` | The original code |

## My fixes to other projects

| Project | Fix |
| :-- | :-- |
| [tqdm](https://github.com/SteinsGatee/tqdm) | The progress bar no longer crashes with `--write-bytes` |
| [dayjs](https://github.com/SteinsGatee/dayjs) | A date rejected by strict parsing stays invalid afterwards |
| [ChatDev](https://github.com/SteinsGatee/ChatDev) | Tool call metadata survives saving and loading a conversation |
| [langchainjs](https://github.com/SteinsGatee/langchainjs) | Fixed-length lists no longer fail early while streaming |
| [Leaflet](https://github.com/SteinsGatee/Leaflet) | Labels no longer run off the map after a pan |

The code belongs to the authors of [VoltAgent/voltagent](https://github.com/VoltAgent/voltagent) and keeps its [original licence](../LICENCE). More of my work is on [my profile](https://github.com/SteinsGatee).
