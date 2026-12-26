# The vault as a website

The Obsidian vault is rendered to a static site with [icosahedrite](https://github.com/MathStruct/Icosahedrite),
the engine all MathStruct sites share,
and is the **front page** of the project's site, [mathstruct.org/LenticulumLM](https://mathstruct.org/LenticulumLM/);
the API documentation and the tutorials are part of it, under `api/dev/`. `docs/make.jl` runs the
tutorials and then `build.sh`; the Docs workflow deploys the result with `deploy_vault.sh`, which also rewrites `dev/`, the site's address until October 2026,
as redirect stubs to the new addresses (`redirects.py`).

## Building locally

```sh
docs/site/build.sh             # builds into docs/vault-build/
docs/site/build.sh --serve     # live preview at http://localhost:8080
```

Needs git and Node ≥ 22.18. The first run clones the engine into `docs/quartz/`
(gitignored) and installs its dependencies; later runs move it to the latest `main`.
`ICOSAHEDRITE_DIR=<your checkout of MathStruct/Icosahedrite>` builds with that checkout instead, to try a
change to the engine on this vault before pushing it. `julia --project=docs docs/make.jl` runs
the tutorials first; without it they are shown without what their code prints.

## How it is put together

| file | is |
|---|---|
| `site.config.ts` | our options: title, address, dates, comments, where the code is, the bibliography |
| `.tikz-cache/` | the rendered TikZ diagrams, keyed by content hash — **committed** |
| `stage_api.py`, `redirects_api.py` | put `docs/src` and the tutorials into the staged vault; redirects at Documenter's addresses, `api/dev/<page>/` |
| `build.sh` | fetches the engine, stages the vault, lints it, builds |

The vault is the whole repository, so the notes live in two places, `vault/` and the
`*.md` beside each `src/*.jl`. The engine wants one directory, so the script
copies them together. Wikilinks resolve by basename, exactly as in Obsidian, so the staged
directory structure only affects breadcrumbs.

## The API documentation and names of code

`docs/src/` is written in Documenter.jl's syntax, which the engine reads: `@autodocs` is a list of the
documented names with their first sentences, each leading to the page with its docstring; `@docs`,
`[…](@ref)`, `[…](@id …)`, `[…](@cite)`, `!!! note` and ``` ``math`` ``` work as before, `@eval` does not. Notes
can be linked as in the vault, `[[Map of Content]]`. The build warns of exported names without a docstring.
In every note, a name such as `` `token_marginals` `` is a link to its docstring (`code` in `site.config.ts`).

## TikZ

The engine renders ```` ```tikz ```` blocks (the Obsidian Inline TikZ format:
`\usepackage` lines, then `\begin{document} … \end{document}`) with
[`node-tikzjax`](https://www.npmjs.com/package/node-tikzjax), each with a dark-mode variant
whose colours are remapped, and caches the SVG under its content hash in `.tikz-cache/`.
Because the cache is committed, a fresh clone — and CI — only renders diagrams that are new or
changed. A block that fails to compile is emitted as its source in a `<pre class="tikz-error">`
and the failure is printed at build time; it does not break the build.

## The one thing to know about `$$`

Obsidian accepts a display-math block written as

```
$$a = b
c = d$$
```

remark-math (what the engine uses) does not: it reads the first line as an unclosed fence and
**silently drops everything after it from the page**. Thirty notes were being truncated this
way before it was caught. `build.sh` now refuses to build if the pattern is present. Put the
fences on their own lines:

```
$$
a = b
c = d
$$
```

## What does not render

- **`meta/`** is excluded — local working material, not tracked in git and not vault content.
