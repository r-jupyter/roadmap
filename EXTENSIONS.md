# Creating an extension

How to create a feature of the R–Jupyter ecosystem: an R package where R
runs, and a JupyterLab extension where JupyterLab runs, in two
repositories. The [architecture](ARCHITECTURE.md) says why features are
split this way.

A feature is **core** or **third-party**:

- **Core**: `library(jupyter)` attaches its R package, and
  [jupyterlab-r](https://github.com/r-jupyter/jupyterlab-r) installs its
  extension. Every notebook has it. For example: notifications and the
  status bar. r-jupyter's maintainers decide which features are core.
- **Third-party**: you load it in the notebooks that need it, after
  `library(jupyter)`. For example: [conflicts](https://github.com/r-jupyter/jupyter.conflicted).
  It may live in r-jupyter or anywhere else.

The two are built the same way. They differ in what their preview
installs, and in what changes once they are merged (see the last two
sections).

## Names

For a feature called `<feature>`:

| What | Name |
| --- | --- |
| R package | `jupyter.<feature>` |
| Extension: repository and PyPI | `jupyterlab-r-<feature>` |
| Extension: npm | `@r-jupyter/jupyterlab-<feature>` |
| Comm target, capability | `r-jupyter.<feature>` |
| MIME types | `application/vnd.r-jupyter.<feature>+json` |

The `r-jupyter` name says who defines a protocol, not which kernels may
use it. A third-party feature outside r-jupyter uses its own prefix.

## The protocol

The R package and the extension speak a versioned protocol, documented in
`PROTOCOL.md` in the repository of the side that defines it: the R
package's when any frontend may implement it, as for notifications; the
extension's when it serves that extension only. Each side accepts the
versions it knows. A change that an older side would misunderstand gets a
new version, and `PROTOCOL.md` changes first.

## The R package

- **hera in `Imports`**: the package talks to the kernel only through
  [hera](https://github.com/r-jupyter/hera)'s exported functions, and
  checks the capabilities it needs (`hera::xeusr_has_capability()`).
  Outside a kernel, it does nothing.
- **Its feature, in `DESCRIPTION`**, so that `jupyter_sitrep()` checks it
  once installed, core or not:

  ```
  Config/jupyter/feature: <Feature>
  Config/jupyter/capability: r-jupyter.<feature>
  Config/jupyter/protocols: 1
  Config/jupyter/extension: jupyterlab-r-<feature>
  ```

- **Tests with `hera::local_mock_kernel()`**, which plays the kernel and
  the frontend. A test with the real packages around it, for example
  conflicted and dplyr, runs in a separate process (callr).
- **CI**: R CMD check on Linux, macOS and Windows, and on the oldest R
  xeus-r supports (4.5.0); formatting with [Air](https://posit-dev.github.io/air/);
  a pkgdown site with the
  [jupyter.pkgdown](https://github.com/r-jupyter/jupyter.pkgdown) template.
- **`Remotes`** for the packages that aren't released yet, hera among
  them.
- **README**: what it does, that it needs the extension too, with a link,
  and the protocol. An `AGENTS.md` for contributors and coding agents.

## The JupyterLab extension

- **From the [JupyterLab extension
  template](https://github.com/jupyterlab/extension-template)**, a
  frontend extension, with tests.
- **It knows nothing of R** where it can avoid it: it implements the
  protocol, not R's rules. It registers its comm target, or renders its
  MIME types, on the kernels of notebooks and consoles. A comm target's
  callback never throws: JupyterLab would close the comm.
- **It announces its protocol** through
  [jupyterlab-frontend-capabilities](https://github.com/r-jupyter/jupyterlab-frontend-capabilities),
  when installed, so that R knows the feature works, and can replay its
  state to pages that connect later.
- **UI tests** with Playwright, in `ui-tests/tests/`, where a Python
  kernel plays the R package's part over `comm`. They run on every pull
  request, and check that nothing R-specific slipped into the extension.
- **pixi** for the tools: `pixi run build`, `test`, `lint`, `ui-test`.
- **README**: what it shows, with screenshots, that it needs the R
  package too, with a link, and how to try it (the preview).

## The preview

The extension runs an example notebook with R, from end to end: the
xeus-r kernel built from source, the R packages, and the extension from
the checkout, all installed in a pixi environment inside the repository.
[jupyterlab-r-notifications](https://github.com/r-jupyter/jupyterlab-r-notifications)
(core) and [jupyterlab-r-conflicted](https://github.com/r-jupyter/jupyterlab-r-conflicted)
(third-party) have one.

| Path | Content |
| --- | --- |
| `pixi.toml` | A `preview` environment (macOS and Linux): building xeus-r, R and the R packages the pins import from conda-forge, JupyterLab and the extension build tools. Its own Jupyter settings and R library, apart from the user's. Tasks `preview`, `preview-setup`, `preview-test`, `media` |
| `pixi.lock` | Committed |
| `preview/pins.txt` | What it installs, in order, at which commit: `kernel`, `r` and `extension` lines |
| `preview/setup.sh` | Installs each pin from its source, skipping those already installed, then the extension from the checkout |
| `preview/test.sh` | Runs the preview's Playwright tests |
| `examples/<feature>.ipynb` | The tour, on the `xr` kernel, as a user would write it |
| `ui-tests/preview/` | The notebook, cell by cell, and what each cell shows; `media.spec.ts` takes the README's screenshots, in the light and dark themes. `playwright.preview.config.js` runs them; the default config keeps `ui-tests/tests` |
| `.github/workflows/preview.yml` | Runs the preview's tests on main, every week, and on demand |

**What it pins:**

- **Core**: xeus-r, hera, and the feature's R package. The notebook starts
  with `library(jupyter.<feature>)`.
- **Third-party**: xeus-r, the packages that `library(jupyter)` attaches,
  `jupyter`, their extensions, and the feature's R package. The notebook
  starts as a user's would:

  ```r
  library(jupyter)
  library(jupyter.<feature>)
  ```

**Rules:**

- Pins are commits of main branches, moved on purpose once the preview
  passes with them. While the R package is still in its first pull
  request, the extension's preview pins that branch, and says so.
- The preview's CI job builds xeus-r, which takes a few minutes: it runs
  on main, weekly and on demand (`gh workflow run preview.yml --ref
  <branch>`, once the workflow is on main), not on every pull request.
  Run the preview locally before asking for a review of a change it
  covers.
- A bug of another component is fixed where it lives, not worked around
  in the preview.

## Once merged

- **Core**: the R package joins `jupyter` (its core packages, `Imports`
  and `Remotes`), and the extension joins jupyterlab-r's dependencies.
- **Third-party**: nothing changes in `jupyter`: `jupyter_sitrep()` finds
  it from its `DESCRIPTION`. Open an issue here to have it listed in the
  [README](README.md).
- **In r-jupyter**, core or not: the feature joins
  [r-jupyter/preview](https://github.com/r-jupyter/preview), its pins and
  its notebook, and the organisation's profile.
- Either way, the extension's preview pins the R package at main.
