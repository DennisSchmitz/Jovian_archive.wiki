_Data shown below is based on public data, [available on ENA via accession ID `PRJNA491626`](https://www.ebi.ac.uk/ena/data/search?query=PRJNA491626). It contains Illumina paired-end data of faeces from Cameroonian patients with the aims of identifying viral gastroenteritis aetiological agents. We have no affiliation to the owners of this dataset._  


***
# Interactive Jovian demo report  

By [clicking here or the button below](https://mybinder.org/v2/gh/DennisSchmitz/Jovian_binder/master?filepath=Notebook_report.ipynb) an interactive Jovian report demo will start. Please note, we are using the free [Binder](https://mybinder.org) service to show you this demo report. Since it's a free service it will take a couple of minutes to start. Furthermore, we had to reduce the data-footprint below 10 MB. So some parts are downsized or omitted due to technical constraints. A local Jovian installation will be fully functional.  
<br>
[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/DennisSchmitz/Jovian_binder/master?filepath=Notebook_report.ipynb)

***
# A static overview of a Jovian report  

## MultiQC report

The Quality Control metrics report is an aggregate report of various bioinformatics tools. In the case of `Jovian`, several statistical sets are shown:
- General statistics of the input samples
- Number of reads with a given insert size for every sample, done with `Picard`
- Number of reads that were aligned with a given reference (default: Human Genome), done with `Bowtie2`
- Number of trimmed reads, done with `Trimmomatic`
- Additional Quality Control statistics provided by `FastQC`

Open an example report in a separate tab by [clicking here](http://htmlpreview.github.io/?https://github.com/DennisSchmitz/Jovian_binder/blob/master/data/krona.html) or see the screenshot below ([click here for a larger version](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_QC-report_PRJNA491626-public-dataset.PNG?raw=true)).  

![QC_report_SS](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_QC-report_PRJNA491626-public-dataset.PNG?raw=true&s=200)

## Read-based composition barchart  

The Read-based composition barchart gives you a quick overview of the contents of each sample processed by `Jovian`.

**Low-quality** reads are those that did not meet the stringency settings as specified in the config file.  
**Unclassified** reads are those that could not be assigned to a taxa.  
**Remaining** reads are those that could not be assembled into contigs longer than the user specified minimum contig length.  

Open an example barchart in a separate tab by [clicking here](http://htmlpreview.github.io/?https://github.com/DennisSchmitz/Jovian_binder/blob/master/data/Sample_composition_graph.html) or see the screenshot below ([click here for a larger version](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_barcharts_PRJNA491626-public-dataset.PNG?raw=true))

![Jovian_barcharts_PRJNA491626-public-dataset.PNG](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_barcharts_PRJNA491626-public-dataset.PNG?raw=true)  

## Metagenomics visualizations

### Interactive metagenomics overview (Krona)

Krona charts give detailed and interactive pie-chart to investigate the contents of your (metagenomic) samples.

Open an example Krona pie-chart in a separate tab by [clicking here](http://htmlpreview.github.io/?https://github.com/DennisSchmitz/Jovian_binder/blob/master/data/krona.html) or see the screenshot below ([click here for a larger version](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_Krona-chart_PRJNA491626-public-dataset.PNG?raw=true))  

![Jovian_Krona-chart_PRJNA491626-public-dataset.PNG](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_Krona-chart_PRJNA491626-public-dataset.PNG?raw=true)

### Heatmaps

Heatmaps are stratified into Superkingdoms, (non-phage) viruses, phages and bacteria. They aggregate the taxonomic classifications of all samples and are particularly useful for larger datasets. When hovering over the heatmaps additional information about that taxa is shown.  

#### Superkingdom heatmap

Open an interactive example in a separate tab by [clicking here](http://htmlpreview.github.io/?https://github.com/DennisSchmitz/Jovian_binder/blob/master/data/heatmaps/Superkingdoms_heatmap.html) or see the screenshot below ([click here for a larger version](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Superkingdom_heatmap.png?raw=true))  

![Superkingdom_heatmap.png](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Superkingdom_heatmap.png?raw=true)

#### Virus heatmap

**Please note, many viruses have no "`order`" taxonomic rank so always check the "`family`" taxonomic rank.**

Open an interactive example in a separate tab by [clicking here](http://htmlpreview.github.io/?https://github.com/DennisSchmitz/Jovian_binder/blob/master/data/heatmaps/Virus_heatmap.html) or see the screenshot below ([click here for a larger version](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Virus_heatmap.png?raw=true))  

![Virus_heatmap.png](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Virus_heatmap.png?raw=true)

#### Phage heatmap

**Please note, many viruses have no "`order`" taxonomic rank so always check the "`family`" taxonomic rank.**

Open an interactive example in a separate tab by [clicking here](http://htmlpreview.github.io/?https://github.com/DennisSchmitz/Jovian_binder/blob/master/data/heatmaps/Phage_heatmap.html) or see the screenshot below ([click here for a larger version](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Phage_heatmap.png?raw=true))  

![Phage_heatmap.png](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Phage_heatmap.png?raw=true)

#### Bacteria heatmap

Open an interactive example in a separate tab by [clicking here](http://htmlpreview.github.io/?https://github.com/DennisSchmitz/Jovian_binder/blob/master/data/heatmaps/Bacteria_heatmap.html) or see the screenshot below ([click here for a larger version](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Bacteria_heatmap.png?raw=true))  

![Bacteria_heatmap.png](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Bacteria_heatmap.png?raw=true)

## Classified scaffolds

A filterable, spreadsheet-like, table showing the taxonomically classified scaffolds in the processed (metagenomic) samples. These scaffolds are annotated with additional metrics/metadata and are listed per-sample and per-scaffold.

As example, see the screenshot below ([click here for a larger version](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_classified-scaffolds_PRJNA491626-public-dataset.png?raw=true))  

![Jovian_classified-scaffolds_PRJNA491626-public-dataset.png](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_classified-scaffolds_PRJNA491626-public-dataset.png?raw=true)

## Unclassified scaffolds ("Dark Matter")

A filterable, spreadsheet-like, table showing the scaffolds that could not be taxonomically classified. These scaffolds are annotated with additional metrics/metadata and are listed per-sample and per-scaffold.

As example, see the screenshot below ([click here for a larger version](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_dark-matter_PRJNA491626-public-dataset.PNG?raw=true))  

![Jovian_dark-matter_PRJNA491626-public-dataset.PNG](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_dark-matter_PRJNA491626-public-dataset.PNG?raw=true)

## Predicted virus hosts:

Shown below are the predicted hosts for viruses found in the processed (metagenomic) samples, ([click here for a larger version](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_host-disease_PRJNA491626-public-dataset.PNG?raw=true)).  

![Jovian_host-disease_PRJNA491626-public-dataset.PNG](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_host-disease_PRJNA491626-public-dataset.PNG?raw=true)

## Virus typing results

The taxonomic classifications shown above are limited to the species level. For several virus families and genera we have typing-tools that facilitate sub-species level taxonomic labeling, AKA "typing". These are shown below. The virus typing outputs are currently not automatically generated via Jovian due to overloading and crashing the web-service. Virus-typing can be optionally performed after a Jovian analysis, however, we kindly ask you to <u>**use this sparingly**</u> as to not overload and break the web-service.  

[Click here](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_NoV-TT_PRJNA491626-public-dataset.PNG?raw=true) for a bigger version of the screenshot below.  

![Jovian_NoV-TT_PRJNA491626-public-dataset.PNG](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_NoV-TT_PRJNA491626-public-dataset.PNG?raw=true)  

[Click here](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_EV-TT_PRJNA491626-public-dataset.PNG?raw=true) for a bigger version of the screenshot below.  

![Jovian_EV-TT_PRJNA491626-public-dataset.PNG](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_EV-TT_PRJNA491626-public-dataset.PNG?raw=true)  

[Click here](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_HAV-TT_PRJNA491626-public-dataset.PNG?raw=true) for a bigger version of the screenshot below.  

![Jovian_HAV-TT_PRJNA491626-public-dataset.PNG](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_HAV-TT_PRJNA491626-public-dataset.PNG?raw=true)  

[Click here](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_RVA-TT_PRJNA491626-public-dataset.PNG?raw=true) for a bigger version of the screenshot below.  

![Jovian_RVA-TT_PRJNA491626-public-dataset.PNG](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_RVA-TT_PRJNA491626-public-dataset.PNG?raw=true)

## Scaffold viewer

This `IGVjs` based viewer allows inspection of SNPs/minority variants (quasispecies), predicted ORFs, depth of coverage and GC contents for each sample and each scaffold interactively and in great detail.

[Click here](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_IGVjs_PRJNA491626-public-dataset.PNG?raw=true) for a bigger version of the screenshot below.  

![Jovian_IGVjs_PRJNA491626-public-dataset.PNG](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_IGVjs_PRJNA491626-public-dataset.PNG?raw=true)

[Click here](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_IGVjs-zoom_PRJNA491626-public-dataset.PNG?raw=true) for a bigger version of the screenshot below.  

![Jovian_IGVjs-zoom_PRJNA491626-public-dataset.PNG](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_IGVjs-zoom_PRJNA491626-public-dataset.PNG?raw=true)

## Minority variant table

A filterable, spreadsheet-like, table listing all minority variants / SNP's identified in the processed (metagenomic) samples. 

[Click here](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_minority-SNP-table_PRJNA491626-public-dataset.PNG?raw=true) for a bigger version of the screenshot below.  

![Jovian_minority-SNP-table_PRJNA491626-public-dataset.PNG](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_minority-SNP-table_PRJNA491626-public-dataset.PNG?raw=true)

## Logging and audit-trail

Software logs, database timestamps, runtime statistics and pipeline settings of the current run are presented to the user.  

Open an example Snakemake_report in a separate tab by [clicking here](http://htmlpreview.github.io/?https://github.com/DennisSchmitz/Jovian_binder/blob/master/data/snakemake_report.html), and see the screenshots below.

[Click here](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_Snakemake-report_PRJNA491626-public-dataset.PNG?raw=true) for a bigger version of the screenshot below.  

![Jovian_Snakemake-report_PRJNA491626-public-dataset.PNG](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_Snakemake-report_PRJNA491626-public-dataset.PNG?raw=true)  

[Click here](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_logging-git-hash-config_PRJNA491626-public-dataset.PNG?raw=true) for a bigger version of the screenshot below.  

![Jovian_logging-git-hash-config_PRJNA491626-public-dataset.PNG](https://github.com/DennisSchmitz/Jovian/blob/assets/images/screenshots/Jovian_logging-git-hash-config_PRJNA491626-public-dataset.PNG?raw=true)  

___

[Binder](https://mybinder.org/) was used for hosting the demo report and [htmlpreview](http://htmlpreview.github.io/) for rendering the HTML files.  
