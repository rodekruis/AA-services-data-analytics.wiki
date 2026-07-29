[Risk workflows — CLIMAAX CRA Handbook](https://handbook.climaax.eu/notebooks/workflows_how_to.html)

CLIMAAX provides climate risk assessment workflows as Jupyter Notebooks that put Methodological Framework into practice — meant to be used as templates or starting points for your own assessment. The notebook format combines code, equations, visualisations and narrative text in one shareable document, supporting reproducible and transparent analysis.

Availability — All workflow notebooks are open source and free, organized by hazard in the CLIMAAX GitHub organization, with static versions rendered in the Handbook. They use MyST Markdown, which doesn't render properly in every viewer (including GitHub's preview) — best read in the Handbook or in JupyterLab with the jupyterlab-myst extension.
Structure — each workflow lives in a numbered subfolder containing at least three files: a workflow description, a hazard assessment notebook, and a risk assessment notebook. Start with the description for methodology and data background; the hazard notebook runs the first computational steps, and the risk notebook builds on its results.
Where to run — four options:
Local machine — most freedom and customization, but requires setup expertise plus local compute and storage. Setup guides exist for command line (recommended), JupyterLab Desktop (minimal CLI use), and Docker.
Binder — run and edit workflows online with no local setup, but changes are lost when the session ends and memory limits may not be enough for large climate datasets.
Docker — a CLIMAAX-maintained image with the same environment used for Binder sessions.
JupyterHub — either your organization's own hub, or the CLIMAAX JupyterHub hosted on ECMWF infrastructure, which is managed by the CLIMAAX team for partners and selected open-call participants.

Hazards covered: river/coastal floods, heavy rainfall, heatwaves, droughts, wildfire, snow, wind, and a multi-hazard infrastructure workflow.