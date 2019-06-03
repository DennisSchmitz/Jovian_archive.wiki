### I get an error saying the directory is locked, what should I do?
Probably an earlier analysis crashed and/or was cancelled by the user while the pipeline was still running. You can unlock the directory by typing `bash jovian --unlock`.  
***
### Why are there multiple lines per taxid in the host/disease information table?
In the Virus-Host interaction database there are sometimes multiple entries for a single taxid, meaning, there are multiple known hosts. Therefore, we follow this formatting and print the different hosts on different lines.  
***
### Why doesn't the virus typing-tool accept my query?
Please see [this](https://github.com/DennisSchmitz/Jovian/issues/29) and [this](https://github.com/DennisSchmitz/Jovian/issues/51) issue. The short answer; they were made for Sanger sequences and are not yet able to to handle NGS datasets. This is a work-in-progress.  
***
### I am missing a certain taxa of which I'm sure is in the dataset. How is that possible?
Could be due to multiple reasons. The first one being the stringency of the analysis: The current default values are quite strict, you might have filtered it away. Please try more relaxed settings, #TODO. The second being the result of the LCA analysis (Lowest Common Ancestor) putting a certain scaffold at a unexpected taxonomic level. Imagine a sequence that is homologous between (pro)phages and bacteria, the lowest common ancestor between phages and bacteria is the theoretical root of all life (i.e. `root` taxonomic level), so you will find it at the taxonomic level (you can try changing the `bitscoreDeltaLCA: 5` to `0` in the [config-file](../../blob/master/profile/pipeline_parameters.yaml). Or you can try using the other LCA option via #TODO. It could also be a result of an erroneous entry in the used public databases, to which a scaffold then gets assigned. If it is anything other than these reasons, please let us know by making an [issue](https://github.com/DennisSchmitz/Jovian/issues).  
***
### I don't care about removing the human data, I have samples that are from other species, can I also automatically remove that?
Yes. Although we focus on patient-privacy since it was developed for clinical samples, you can enter any reference sequence you like. You can do that by changing `background_ref: /path/to/file/genome.fa` into the location of your desired background removal organisms in the [config-file](../../blob/master/profile/pipeline_parameters.yaml). The only limitations are that it is a `fasta` file and that is indexed via `bowtie2`, although this latter process will be automated in a future version.  
***
### How can some scaffolds still be assigned to `Homo sapiens`? I thought Jovian removed human data?
The human genome is a consensus genome built from many individuals from around the globe. It does not capture all diversity in the human gene pool and therefore cannot completely remove all human data. You can improve this by selecting a reference genome that is closer to your target population, e.g. if you sequence mainly Dutch samples, the [GoNL genome](http://www.nlgenome.nl/) might be better suited. 
***