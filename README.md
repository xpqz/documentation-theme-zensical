# Documentation Theme (Zensical)

The Dyalog house style for project documentation built with
[Zensical](https://zensical.org/), the successor to Material for MkDocs:
fonts, brand colours, images and the shared configuration.

This is the Zensical counterpart to
[`documentation-theme`](https://github.com/Dyalog/documentation-theme), which
targets Material for MkDocs and stays in use for MkDocs projects: one style
repository per generator.

The aim is stock Zensical wherever possible, so that Zensical updates arrive
without anything here needing to change. Every line of `css/dyalog.css` has to
earn its place: fonts and colours aside, it holds three rules.

## What's here

| Path                    | Contents                                                        |
| ----------------------- | --------------------------------------------------------------- |
| `css/dyalog.css`        | Fonts, the light and dark colour schemes, and three rules       |
| `theme/mkdocs_theme.yml`| Defaults for `[project.theme]`: variant, logo, favicon, palette |
| `theme/main.html`       | The "not the latest version" banner for versioned sites         |
| `zensical.example.toml` | The project-level settings to copy into each `zensical.toml`    |
| `fonts/APL387`          | [APL387](https://github.com/Dyalog/APL387), used for all code   |
| `fonts/IBMPlexSans`     | Body text, regular and bold with italics                        |
| `fonts/JetBrainsMono`, `fonts/BeVietnamPro` | Shipped but not referenced by the stylesheet |
| `images`                | Favicon, Dyalog logos and issue-type icons                      |

## Using it

Zensical only copies files from inside `docs_dir`, and it does not follow
symlinks, so the theme has to live under `docs/`. The logo and favicon paths
in `theme/mkdocs_theme.yml` assume it is mounted at `docs/documentation-theme-zensical`:

```shell
git submodule add https://github.com/xpqz/documentation-theme-zensical docs/documentation-theme-zensical
```

Clone projects that use it with `git clone --recurse-submodules`, or run
`git submodule update --init` in an existing clone. CI checkouts need
`submodules: recursive` (`actions/checkout`).

The configuration comes in two parts, because Zensical cannot import one
configuration file into another:

1. **Theme settings are inherited.** Point `custom_dir` at `theme/` and
   Zensical reads `theme/mkdocs_theme.yml` as the defaults for
   `[project.theme]`: the modern variant, logo, favicon, self-hosted fonts and
   the light and dark palettes. A key set in the project's `zensical.toml`
   replaces the default; a list replaces the default list whole. Updating
   these is a commit here and a submodule bump in each project.
2. **Project settings are copied.** `extra_css`, `exclude_docs`, `copyright`
   and the social links are project-level, which a theme cannot supply. Copy
   them from [`zensical.example.toml`](zensical.example.toml) and keep them in
   step with it.

A project's `zensical.toml` therefore needs the contents of
`zensical.example.toml` plus its own `site_name`, `nav` and so on. The
`[project.theme]` table is two keys:

```toml
[project.theme]
custom_dir = "docs/documentation-theme-zensical/theme"
features = ["content.code.copy", "navigation.sections"]
```

`custom_dir` can only name one directory, so `theme/` also holds the one
template every versioned site needs: `main.html`, which fills Zensical's
`outdated` block with the "not the latest version" banner.

Zensical copies `mkdocs_theme.yml` to the root of the built site. It holds
nothing but the defaults above.

### Copyright and build stamp

The copyright line in `zensical.example.toml` carries three placeholders,
`$CURRENT_YEAR`, `$BUILD_DATE` and `$GIT_INFO`, which the deploy job fills in
before building. Local builds show them as written.

```yaml
- name: Git info
  id: gitinfo
  run: |
    echo "GIT_INFO=$(git rev-parse --abbrev-ref HEAD):$(git rev-parse --short HEAD)" >> "$GITHUB_OUTPUT"
    echo "BUILD_DATE=$(date +'%Y-%m-%d')" >> "$GITHUB_OUTPUT"
    echo "CURRENT_YEAR=$(date +'%Y')" >> "$GITHUB_OUTPUT"
- name: Substitute copyright variables in zensical.toml
  env:
    GIT_INFO: ${{ steps.gitinfo.outputs.GIT_INFO }}
    BUILD_DATE: ${{ steps.gitinfo.outputs.BUILD_DATE }}
    CURRENT_YEAR: ${{ steps.gitinfo.outputs.CURRENT_YEAR }}
  run: |
    cp zensical.toml zensical.toml.bak
    envsubst '$BUILD_DATE $GIT_INFO $CURRENT_YEAR' \
      < zensical.toml.bak > zensical.toml
    rm zensical.toml.bak
```

The line also carries the "Made with Zensical" credit, so
`extra.generator` is off.

Publishing with [mike](https://github.com/squidfunk/mike): after checkout the
submodule's working tree carries a `.git` pointer file, which Zensical copies
into the site and mike's `git fast-import` rejects. Delete it before deploying
(`rm -f docs/documentation-theme-zensical/.git`).

### Fonts on Windows, macOS and Linux

The site needs nothing installed: the stylesheet loads its fonts as `woff2`
from this directory, so pages render the same on every OS and browser.

To see APL glyphs while authoring, install APL387 as a desktop font for your
editor. The `woff2` here is a web format that desktop systems do not install;
take the TTF from the [APL387 releases](https://github.com/Dyalog/APL387/releases):

- **Windows:** right-click `APL387.ttf` and choose *Install* (or *Install for
  all users*).
- **macOS:** open `APL387.ttf` and click *Install Font* in Font Book, or copy it
  to `~/Library/Fonts/`.
- **Linux:** copy it to `~/.local/share/fonts/` and run `fc-cache -f`.

Then set the editor's font, e.g. in VS Code `"editor.fontFamily": "APL387"`.

## Design notes

### Colours

The palette is taken from the Dyalog brand guidelines. Its primary colours are
ten-step scales (10 lightest to 100 darkest), and each scheme uses the step
that passes WCAG AA on its own background.

| Role             | Light                   | Dark                     |
| ---------------- | ----------------------- | ------------------------ |
| Page             | White (stock)           | Raisin `#232222`         |
| Text             | Raisin `#232222`        | Lotion `#f2f1f0`         |
| Links            | Orange 70 `#ad4913`     | Orange 40 `#ff8842`      |
| Accent (hover)   | Lavender 50 `#685bc7`   | Lavender 30 `#a49ddd`    |
| Code background  | Lotion `#f2f1f0`        | Gunmetal 100 `#151624`   |

Base orange `#ff6a13` is only 2.87:1 as text on white, so links take step 70
(5.62:1) on light and step 40 (6.69:1) on dark. The logo stays base orange in
both schemes, as the guidelines ask.

The modern variant paints the header, navigation drawer and overlays from a
separate translucent variable, `--md-default-bg-color--light`. The dark scheme
sets it to Raisin at stock's 54% opacity so the header matches the page.

The primary colours are not set: under the modern variant they only reach
primary buttons and the progress bar, which the documentation does not use.

### Rules beyond fonts and colours

- **`pre > code.language-apl { line-height: 1.2 }`** joins the box characters
  in boxed output (`]box`, `DISPLAY`), which the stock line-height leaves
  gapped. If session examples are split into an `apl` input block and a `text`
  output block, the selector needs `pre > code.language-text` as well.
- **`.md-typeset h1 code { display: inline-block }`** keeps the calling syntax
  in a reference page title from breaking mid-expression. It moves to the next
  line whole and wraps only when it is wider than the screen, so narrow phones
  do not scroll sideways.

- **`.md-copyright .copy` and `.copy-status`** make the build stamp, a real
  `<button>` so that it is keyboard-operable, read as inline text, keep its
  focus ring, and separate the "copied" status from it.

### Social icons

The seven links in `zensical.example.toml` follow the order of the footer on
dyalog.com and use each brand's bare logo from Font Awesome, the only bundled
icon set that covers all seven.

## Licences

Fonts keep their original licences; see the `LICENCE` file in each font
directory. `LICENCE` at the root covers the rest.
