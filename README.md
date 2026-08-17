# Nobble-Buttons.github.io

The landing page at [nobble-buttons.github.io](https://nobble-buttons.github.io/).

**The repository name is load-bearing.** GitHub serves a repository at the bare
`<account>.github.io` root only when the name matches the account exactly. This one was
`Nobble-Button.github.io` — singular — for its whole life, so GitHub treated it as an ordinary
project and served it at `/Nobble-Button.github.io/` instead of the root. Renaming it is what
promoted it; do not rename it back.

## What is here

Three static files and no build step:

| File | What it is |
|---|---|
| `index.html` | the page. Self-contained: styles, script and favicon are inline, nothing is fetched. |
| `404.html` | what GitHub serves for an unknown path under this domain. |
| `.nojekyll` | stops GitHub running Jekyll over the branch, which would drop underscore-prefixed paths. |

It previously held an unmodified [Just the Docs](https://just-the-docs.github.io/just-the-docs/)
template with placeholder pages. None of it was ever written for Nobble, so it was removed rather
than edited, along with the history that only recorded the scaffolding being set up.

## Publishing

Settings → Pages → deploy from a branch, `main`, `/ (root)`. There is nothing to build, so a push
is a deploy.

## Before you write anything here

**This repository is public, and so is the page.** The rest of the project is not. Nothing
belonging to the hardware goes in — no part numbers, no board geometry, no unreleased mechanical
detail — in the page, in a comment, or in a commit message.

The page's claims are deliberately narrow: what the product is, that the SDK exists and is usable,
and that the hardware does not ship yet. Keep it that way. A landing page that overstates where a
project is becomes a thing you have to walk back in public.

The documentation this page links to lives in
[`nobble-sdk`](https://github.com/Nobble-Buttons/nobble-sdk) and is built by its own workflow.
Nothing here generates it.
