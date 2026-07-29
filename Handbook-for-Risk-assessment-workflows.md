 ## [Risk workflows — CLIMAAX CRA Handbook](https://handbook.climaax.eu/notebooks/workflows_how_to.html)

CLIMAAX provides climate risk assessment workflows as **Jupyter Notebooks** that put the Methodological Framework into practice — meant to be used as templates or starting points for your own assessment. The notebook format combines code, equations, visualisations and narrative text in one shareable document, supporting reproducible and transparent analysis.

### Availability

All workflow notebooks are open source and free, organized by hazard in the [CLIMAAX GitHub organization](https://github.com/climaax/), with static versions rendered in the Handbook. They use [MyST Markdown](https://mystmd.org/), which doesn't render properly in every viewer (including GitHub's preview) — best read in the Handbook or in JupyterLab with the `jupyterlab-myst` extension.

### Structure

Each workflow lives in a numbered subfolder containing at least three files:

- a **workflow description** — start here for methodology and data background
- a **hazard assessment** notebook — runs the first computational steps
- a **risk assessment** notebook — builds on the hazard results

### Where to run

| Option | Notes |
| --- | --- |
| **Local machine** | Most freedom and customization, but requires setup expertise plus local compute and storage. Guides for [command line](https://handbook.climaax.eu/notebooks/workflows_how_to/cli.html) (recommended), [JupyterLab Desktop](https://handbook.climaax.eu/notebooks/workflows_how_to/jupyterlab_desktop.html) (minimal CLI use), and [Docker](https://handbook.climaax.eu/notebooks/workflows_how_to/docker.html). |
| **Binder** | Run and edit online with no local setup. Changes are lost when the session ends, and memory limits may not be enough for large climate datasets. |
| **Docker** | CLIMAAX-maintained image with the same environment used for Binder sessions. |
| **JupyterHub** | Your organization's own hub, or the CLIMAAX JupyterHub on ECMWF infrastructure — managed by the CLIMAAX team for partners and selected open-call participants. |

> **Hazards covered:** river/coastal floods, heavy rainfall, heatwaves, droughts, wildfire, snow, wind, and a multi-hazard infrastructure workflow.