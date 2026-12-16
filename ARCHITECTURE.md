# Architecture

How the R–Jupyter ecosystem is split, and why. This page covers the
ecosystem as a whole. Each project documents its own responsibilities in
its repository.

## Principles

**A thin, capable kernel.** xeus-r runs R code and speaks the Jupyter
protocol, natively and in WebAssembly. It provides capabilities, not
products: it can publish display data, open comms or answer a debugger,
but data viewers, help browsers and widgets are built on top of it.

**hera is the extension API.** R packages reach the kernel through hera.
Each kernel capability has a fixed contract: a new contract is a new
capability, and hera checks what the kernel provides
(`xeusr_capabilities()`). hera and the kernel can therefore be released
independently, and packages can depend on hera without depending on a
particular kernel release.

**Features are extensions.** A data viewer, a debugger frontend, an
environment explorer or a help viewer is, wherever practical, an
extension: an R package on hera, a JupyterLab extension, or both.

**Extensions are independent.** They have their own maintainers,
repositories and releases. They don't need to live in the r-jupyter
organisation to be part of the ecosystem.

**Extensions shape the kernel.** When an extension needs something the
kernel doesn't provide, that need is the reason to add a capability.
Capabilities are added for a concrete use, not in anticipation.

**Shared protocols over private ones.** Prefer the Jupyter protocol and
existing protocols that don't depend on R, and frontend components that
other kernels can reuse. A frontend extension that knows nothing of R can
serve other languages too.

**R-first, not R-only.** R doesn't only have to catch up with Python in
Jupyter: where neither has a way to do something, R can lead. When an
experiment finds such a gap, we build the capability for any kernel, driven
by R: a frontend extension that doesn't know which language it talks to, a
protocol documented on its own, with JSON payloads and no R-specific
representation, and an idiomatic R package on top. A short demonstration in
another language, such as Python over `comm`, checks that nothing R-specific
slipped in, without committing us to maintain a package for that language.
What works can then be proposed to the wider Jupyter community.

**Native and WebAssembly alike.** The same extension should work in
JupyterLab with a native kernel and in JupyterLite. Comms and MIME
bundles work in both; local sockets, files and HTTP servers on the
kernel's machine don't.

## Responsibilities

| Part | Responsible for | Not responsible for |
| --- | --- | --- |
| xeus-r | Executing R code; the Jupyter protocol (execution, completion, inspection, comms, interrupts, debugging); capturing plots; the native and WebAssembly builds; the capabilities hera calls | Rich representations of particular classes; frontend features; anything that can live in a package |
| hera | The R API for extensions: `mime_bundle()` and `mime_types()`, `display()`, comms, `cell_options()`, capability checks, a mock kernel for tests. Degrades gracefully outside a kernel | Rendering particular classes (data frames, help pages); frontend code |
| R packages on hera | Representations of their own classes; features that need R, such as answering a viewer's requests | Talking to the kernel other than through hera |
| JupyterLab extensions | Showing what R sends: renderers for MIME types, panels, widgets | Knowing R, where it can be avoided |

## Settled and open

**Settled:**

- The kernel works without hera, and hera is a separate package
  ([xeus-r#314](https://github.com/jupyter-xeus/xeus-r/issues/314)).
- Packages add representations through `mime_bundle()` and
  `mime_types()` methods, with hera in `Suggests`. A value with a
  `print()` method shows as `print()` shows it, and richer
  representations are opt-in
  ([hera#19](https://github.com/r-jupyter/hera/issues/19)).
- hera calls the kernel through versioned capabilities.
- MIME types and comm targets defined in this ecosystem use the
  `r-jupyter` name, for example `application/vnd.r-jupyter.error+json`.
  The name says who defines them, not which kernels may use them.

**Open:** the issues of this repository labelled `exploring`, which
include both proposals and requests for kernel capabilities. Each says
what is not decided yet. Look there before opening a new one.
