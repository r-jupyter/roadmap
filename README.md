# r-jupyter roadmap

Roadmap, proposals and cross-project initiatives for the R–Jupyter
ecosystem.

Each repository tracks what it is building. This one tracks what the
ecosystem could become: ideas for new extensions, questions that span
several projects, and capabilities that extensions need from the kernel.
Anyone can open an issue here. You don't need to commit to building
anything, and neither do we.

## The ecosystem

| Project | What it does | Where to talk about it |
| --- | --- | --- |
| [xeus-r](https://github.com/jupyter-xeus/xeus-r) | The Jupyter kernel for R, native and WebAssembly (JupyterLite). Part of Project Jupyter's jupyter-xeus organisation | [xeus-r issues](https://github.com/jupyter-xeus/xeus-r/issues) |
| [hera](https://github.com/r-jupyter/hera) | The R package for extending the kernel: rich representations, display, comms, cell options, a mock kernel for tests | [hera issues](https://github.com/r-jupyter/hera/issues) |
| [jupyter.htmlwidgets](https://github.com/r-jupyter/jupyter.htmlwidgets) and [jupyterlab-r-htmlwidget](https://github.com/r-jupyter/jupyterlab-r-htmlwidget) | htmlwidgets as live widgets: the R package and the JupyterLab extension | Their own issues |
| [jupyterlab-r-errors](https://github.com/r-jupyter/jupyterlab-r-errors) | R errors and backtraces as panels | Its own issues |
| [jupyter.notifications](https://github.com/r-jupyter/jupyter.notifications) and [jupyterlab-r-notifications](https://github.com/r-jupyter/jupyterlab-r-notifications) | Notifications from R, shown by JupyterLab's own notification system: the R package, which documents the protocol for any frontend, and the JupyterLab extension (experiment, #7) | Their own issues |
| [jupyterlab-r-progress](https://github.com/r-jupyter/jupyterlab-r-progress) | Progress of R code, on the cell and in the status bar (design stage) | Its own issues |
| [jupyter.widgets.base](https://github.com/r-jupyter/jupyter.widgets.base), [.controls](https://github.com/r-jupyter/jupyter.widgets.controls), [.generate](https://github.com/r-jupyter/jupyter.widgets.generate) | Jupyter widgets from R (proofs of concept) | Their own issues |

An extension doesn't need to live in the r-jupyter organisation to be
part of the ecosystem. [Creating an extension](EXTENSIONS.md) says how to
build one, core or third-party. If you build one, open an issue to have it
listed here.

The [architecture](ARCHITECTURE.md) page says what each part is
responsible for, and the principles behind the split.

## Where to open an issue

- **A bug, or a feature of one project:** that project's issues.
- **A bug you can reproduce but can't place:** for example a widget that
  works in JupyterLab but stays blank in JupyterLite, which could come
  from the R package, the frontend extension, hera or the kernel. Open a
  [plain issue](https://github.com/r-jupyter/roadmap/issues/new) here,
  with the projects and environment involved. We link the issue in the
  project concerned once it is found.
- **A capability the kernel is missing** for something you are building
  (an event, a message, access to some state): open a
  [kernel capability](https://github.com/r-jupyter/roadmap/issues/new?template=capability.yml)
  issue here if you aren't sure where it belongs, or go straight to hera
  or xeus-r if you know. Say what you are building: requirements from
  real extensions shape the kernel's API.
- **A new extension, or an idea that spans several projects:** a
  [proposal](https://github.com/r-jupyter/roadmap/issues/new?template=proposal.yml)
  here.
- **A question, or an extension you want listed:** a
  [plain issue](https://github.com/r-jupyter/roadmap/issues/new).

## Proposals

A proposal is an issue, not a document to get approved. Write down the
idea, what it needs, and what you don't know yet. Rough is fine.

Its labels say where it stands:

- `exploring`: open for discussion. Most proposals stay here for a while.
- `direction`: the maintainers of the projects concerned agree this is
  the way to go. That is not a promise that anyone will build it.
- `graduated`: it has a home of its own, and the issue links to it.
- `parked`: not now. The issue says why, and it can be reopened.

A proposal graduates when someone wants to build it and it has a clear
shape. It then moves to:

- **an issue in an existing repository**, when it belongs to one
  (a capability of hera or xeus-r, for example);
- **issues in several repositories**, when each has a part to do: an
  event in the kernel, its API in hera, its use in a frontend extension.
  The roadmap issue links to each and stays open while shared decisions
  remain, such as the protocol between them or the order of the work;
- **a repository of its own**, whoever maintains it and wherever it
  lives. Extensions have their own maintainers and their own releases.

The roadmap issue links to where the work happens, and is closed once
that work can go on without it. No repository is created ahead of a
concrete need.

## Labels

| Label | Meaning |
| --- | --- |
| `proposal` | A new extension or initiative |
| `capability` | Something extensions need from the kernel or hera. Labelled `exploring` too until it is decided |
| `exploring`, `direction`, `graduated`, `parked` | Where a proposal stands |
| `kernel`, `hera`, `frontend`, `protocol` | Which part it involves |
| `webassembly` | Concerns the WebAssembly kernel (JupyterLite) |
| `documentation` | Documentation across projects |

## Code of conduct

Project Jupyter's
[code of conduct](https://github.com/jupyter/governance/blob/main/conduct/code_of_conduct.md)
applies here.
