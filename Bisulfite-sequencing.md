### WHAT?
- to determine which C in a DNA sequence is methylated
- unmethylated C will be converted to U(Uracil), which will pair with A.    C -> U:A
- methylated C will remain intact. 
  - before: **C C C C** G G G **C** G G A A G **C** T G _C_ G G G _C_ G G
  -  after : **T T T T** G G G **T** G G A A G **T** T G _C_ G G G _C_ G G  

![image](https://user-images.githubusercontent.com/3407502/55544440-fc6a9b80-56c2-11e9-8e03-32066bdbfc25.png)

- Limitations
  - **5-Hydroxymethylcytosine** a new mammalian DNA modification 5-hydroxymethylcytosine converts to cytosine-5-methylsulfonate upon bisulfite treatment, which then reads as a C when sequenced. Therefore, bisulfite sequencing cannot discriminate between 5-methylcytosine and 5-hydroxymethylcytosine.
  - **Incomplete conversion** Bisulfite sequencing relies on the conversion of every single unmethylated cytosine residue to uracil. If conversion is incomplete, the subsequent analysis will incorrectly interpret the unconverted unmethylated cytosines as methylated cytosines, resulting in false positive results for methylation. 
  - **Degradation of DNA during bisulfite treatment** A major challenge in bisulfite sequencing is the degradation of DNA that takes place concurrently with the conversion. The conditions necessary for complete conversion, such as long incubation times, elevated temperature, and high bisulfite concentration, can lead to the degradation of about 90% of the incubated DNA. Given that the starting amount of DNA is often limited, such extensive degradation can be problematic. 

### Mapping
SOAP, BOWTIE2, BWA, LAST, GEM


[Bismark](https://www.bioinformatics.babraham.ac.uk/projects/bismark/Bismark_User_Guide.pdf)






### Ref
[Genestack tutorial](https://genestack-user-tutorials.readthedocs.io/tutorials/Methylation_profiling/):
- Setting up a WGBS experiment
- Quality control of bisulfite sequencing reads
- Preprocessing of the raw reads: trimming adaptors, contaminants and low quality bases
- Bisulfite sequencing mapping of the preprocessed reads onto a reference genome
- Merging the mapped reads
- Quality control of the mapped reads
- Methylation ratio analysis
  - Trim N end-repairing fill-in bases set to “3”. This option allows to trim 3 bases from the read end to remove the DNA overhangs created during read end-repair in library preparation. It is important   because this end repair procedure may introduce artefacts if the repaired bases contain methylated cytosines.
  - Report only unique mappings
  - Discard duplicated reads option to remove duplicated reads which have identical sequences and could be the result of library preparation. These reads could be mapped to the same position and distort results of downstream analysis.
- Exploring the genome methylation levels in Genome Browse


[Optimized Workflow for Bisulfite Sequencing Data Analysis](https://www.sevenbridges.com/optimized-workflow-for-bisulfite-sequencing-data-analysis/)
- Bismark toolkit which deploys three-letter mapping algorithm and uses Bowtie as an internal aligner.

