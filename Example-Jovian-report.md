_Data shown below is based on public data, [available on ENA via accession ID `PRJNA491626`](https://www.ebi.ac.uk/ena/data/search?query=PRJNA491626). It contains Illumina paired-end data of faeces from people with gastroenteritis._  


***
# An interactive Jovian report  

Please click the Binder button below to access it. Please note, some parts are omitted or static due to technical constraints. When Jovian is locally installed it is fully functional.  
<br>
[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/DennisSchmitz/Jovian_binder/master?filepath=Notebook_report.ipynb)

***
# A static overview of a Jovian report  

MultiQC summarizes many QC metrics, including read quality, insert-size distribution, biases, etc.:  
<br>

![Jovian_QC-report_PRJNA491626-public-dataset.PNG](../blob/assets/images/screenshots/Jovian_QC-report_PRJNA491626-public-dataset.PNG?raw=true)

Summary barchart of the entire dataset:  
<br>
![Jovian_barcharts_PRJNA491626-public-dataset.PNG](../blob/assets/images/screenshots/Jovian_barcharts_PRJNA491626-public-dataset.PNG?raw=true)  

Metagenomics visualizations:  
_N.B. they are represented through three different visualizations._  

Krona pie-charts give sample level overview:  
<br>
![Jovian_Krona-chart_PRJNA491626-public-dataset.PNG](../blob/assets/images/screenshots/Jovian_Krona-chart_PRJNA491626-public-dataset.PNG?raw=true)

Heatmaps stratified to different taxonomic levels give an overview of the complete dataset:  
<br>
![Jovian_heatmap_PRJNA491626-public-dataset.PNG](../blob/assets/images/screenshots/Jovian_heatmap_PRJNA491626-public-dataset.png?raw=true)

Interactive spreadsheet tables show all classified scaffolds and their metrics:  
_N.B. It allows filtering on certain metrics to facilitate in-depth analyses, e.g. taxonomic level (species up to superkingdom), length, number of ORFs, percentage GC, depth of coverage, etc._  
<br>
![Jovian_classified-scaffolds_PRJNA491626-public-dataset.png](../blob/assets/images/screenshots/Jovian_classified-scaffolds_PRJNA491626-public-dataset.png?raw=true)

"Dark matter" is reported:  
<br>
![Jovian_dark-matter_PRJNA491626-public-dataset.PNG](../blob/assets/images/screenshots/Jovian_dark-matter_PRJNA491626-public-dataset.PNG?raw=true)

Scaffolds are annotated with host and disease information:  
<br>
![Jovian_host-disease_PRJNA491626-public-dataset.PNG](../blob/assets/images/screenshots/Jovian_host-disease_PRJNA491626-public-dataset.PNG?raw=true)

The genotypes for Caliciviridae, Picornaviridae, Hepatoviruses, Orthohepeviruses, Rotaviruses, Papillomaviridae and Flaviviridae are reported:  
<br>
![Jovian_NoV-TT_PRJNA491626-public-dataset.PNG](../blob/assets/images/screenshots/Jovian_NoV-TT_PRJNA491626-public-dataset.PNG?raw=true)
![Jovian_EV-TT_PRJNA491626-public-dataset.PNG](../blob/assets/images/screenshots/Jovian_EV-TT_PRJNA491626-public-dataset.PNG?raw=true)
![Jovian_HAV-TT_PRJNA491626-public-dataset.PNG](../blob/assets/images/screenshots/Jovian_HAV-TT_PRJNA491626-public-dataset.PNG?raw=true)
![Jovian_RVA-TT_PRJNA491626-public-dataset.PNG](../blob/assets/images/screenshots/Jovian_RVA-TT_PRJNA491626-public-dataset.PNG?raw=true)

The "Scaffold viewer":  
_It is based on IGVjs and allows in-depth alignment inspection. It contains information about: depth of coverage, GC contents, predicted ORFs and minority variants (quasispecies)._  
<br>
![Jovian_IGVjs_PRJNA491626-public-dataset.PNG](../blob/assets/images/screenshots/Jovian_IGVjs_PRJNA491626-public-dataset.PNG?raw=true)
![Jovian_IGVjs-zoom_PRJNA491626-public-dataset.PNG](../blob/assets/images/screenshots/Jovian_IGVjs-zoom_PRJNA491626-public-dataset.PNG?raw=true)

SNP information:  
<br>
![Jovian_minority-SNP-table_PRJNA491626-public-dataset.PNG](../blob/assets/images/screenshots/Jovian_minority-SNP-table_PRJNA491626-public-dataset.PNG?raw=true)

Audit trail:  
Software logs, database timestamps, runtime statistics and pipeline settings of the current run are presented to the user.  
<br>
![Jovian_Snakemake-report_PRJNA491626-public-dataset.PNG](../blob/assets/images/screenshots/Jovian_Snakemake-report_PRJNA491626-public-dataset.PNG?raw=true)
![Jovian_logging-git-hash-config_PRJNA491626-public-dataset.PNG](../blob/assets/images/screenshots/Jovian_logging-git-hash-config_PRJNA491626-public-dataset.PNG?raw=true)
