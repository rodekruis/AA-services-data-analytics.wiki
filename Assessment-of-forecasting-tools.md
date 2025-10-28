# Riverine flood repo's

## GloFAS and river depth analysis
Code repository: [GloFAS and river depth analysis](https://github.com/rodekruis/GloFAS-analysis-South-Sudan)

Overview: This code aims to compare river discharge data from GloFAS (both historical and forecast) with river depth data.
Case study: This is part of a [project](https://crm.510.global/#Project/view/65b8d54fc82b3e699) led by the Netherlands Red Cross' data and digital unit, 510, where the river depth data were provided by the National Authority in South Sudan. 

Contact: [castledan](https://github.com/castledan)


## Impact-based assesment of GloFAS and Google FloodHub river discharge data

Code repository: [river-flood-data-analysis](https://github.com/rodekruis/river-flood-data-analysis)

Overview: This repository contains scripts that together perform an analysis of [GloFAS](https://global-flood.emergency.copernicus.eu/)'s and [Google FloodHub](https://sites.research.google/floods/l/0/0/3)'s predictive performance of river discharge data. For both, the data is downloaded, processed to a uniform type, and, subsequently, their accuracies (e.g. by probability of detection (POD) and false alarm ratio (FAR)) are assessed using impact data.

For downloading (continuous real-time) Google FloodHub data going back to July 2024, see the subrepo: https://github.com/valentijn7/GoogleFloodHub-data-extractor.

Contact: [valentijn7](https://github.com/valentijn7), [ERKuipers](https://github.com/ERKuipers)

## GFM flood impact estimation

Code repository: [GFM-flood-impact-estimation](https://github.com/rodekruis/GFM-flood-impact-estimation)

Overview: This repository provides a workflow to estimate and compare flood exposure across multiple datasets using flood extents from the Global Flood Monitoring (GFM) product ([GFM Wiki](https://extwiki.eodc.eu/en/GFM)). The workflow can be executed for individual flood events, defined by an administrative boundary (AOI – Area of Interest). This boundary is used to mask the flood extent.

The main script calculates:
- Number of people exposed to the flood  
- Number of buildings located within the flooded area

Contact: [maaikeuijtt](https://github.com/maaikeuijtt)