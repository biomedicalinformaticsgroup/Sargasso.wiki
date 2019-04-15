<details><summary>Bisulfite sequencing</summary>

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
GEM(7), BSMAP(488) VAliBS(1), BS-Seeker2(155) BISMARK(1363)

---

[Bismark](https://www.bioinformatics.babraham.ac.uk/projects/bismark/Bismark_User_Guide.pdf)
[Bisulfite-converted duplexes for the strand-specific detection and quantification of rare mutations](https://www.pnas.org/content/114/18/4733)

- 2011 first published, latest doc is 2016. 
- This is a perl program using bowtie2

![image](https://user-images.githubusercontent.com/3407502/55551528-f381c600-56d2-11e9-8dde-c3e0073f85a5.png)
![image](https://user-images.githubusercontent.com/3407502/55552171-90912e80-56d4-11e9-9168-5160e5b98d1c.png)

---

[VAliBS: a visual aligner for bisulfite sequences](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5657078/)
- 2017 This is a C GUI program
- in order to obtain methylation information, the DNA was dissolved into two single strands, where the underlined letter C marked the methylated cytosine. After bisulfite treated, non-methylated cytosine (C) will convert into uracil (U). Then PCR makes U converted into thymine (T), at the same time a double strand is synthesized based on each single strand (as shown in step 2 of Fig. 1). Different from normal mapping, the bisulfite mapping allows T to match C and A to match G in the reference. By comparing un-bisulfite-treated to bisulfite-treated sequences, we can identify where cytosine is methylated.
![image](https://user-images.githubusercontent.com/3407502/55558689-8119e180-56e4-11e9-8771-3ea2663c5795.png)

- The existing mapping tools for bisulfite-treated sequences can be categorized into two groups: wild-card aligners and three-letter aligners. The common character of wild-card aligners is to replace cytosines in the sequenced reads with wild-card Y nucleotides to allow bisulfite mismatches.
- On the other hand, three-letter aligners, convert C to T in both sequenced reads and genome reference prior to performing the reads mapping by using modified conventional aligners. Three-letter strategy makes it easier to reuse non-bisulfite aligner as an internal module, with these non-bisulfite aligners improved, it is convenient to replace the internal module.
![image](https://user-images.githubusercontent.com/3407502/55559794-e2db4b00-56e6-11e9-9c94-82a16f710054.png)
![image](https://user-images.githubusercontent.com/3407502/55560517-49149d80-56e8-11e9-88e3-e41d380b51e8.png)

--- 
2013
[BS-Seeker2: a versatile aligning pipeline for bisulfite sequencing data](https://bmcgenomics.biomedcentral.com/articles/10.1186/1471-2164-14-774)
- 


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


</details>


---


<details><summary> Tools </summary>

### Checking bsmap
- [paper](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-10-232)
  - In the mammalian genome, although ~19% of the bases are Cs and another 19% are Gs, only ~1.8% of dinucleotides are CpG dinucleotides. 
  - As a result, we expect the overall C content of bisulfite reads to be reduced by ~50%.
  - We used the general premise that all the C positions in the genome, where the asymmetric C/T transition can occur, are already known and can be used to guide the mapping of bisulfite reads. BSMAP masks Ts in the bisulfite reads as Cs (i.e., reverse bisulfite conversion) only at C positions in the original reference while keeping all other Ts in the bisulfite reads unchanged. BSMAP then maps the masked BS read directly to the reference. The asymmetric C/T conversion is achieved through position-specific bitwise masking of the bisulfite reads; 
  - if REF is C, T/C in reads does not count as a mismatch. 
![image](https://user-images.githubusercontent.com/3407502/55892340-1702b000-5bae-11e9-9150-f92691a6a89c.png)
  - **BSMAP can also report non-unique multiple hits with a user-defined maximum number of mismatches.**

```bash
docker run -it --mount src=/srv,target=/srv,type=bind,readonly --name test_bsmap  sidb_base:1.4.0 bash
cd /tmp
wget https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/bsmap/bsmap-2.74.tgz -O /tmp/bsmap.tar.gz

tar -xf /tmp/bsmap.tar.gz
cp /srv/data/genome/human/ensembl-95/human_primary_assembly.fa .

cd /tmp/bsmap-2.74 
sed -i '1 a #include<unistd.h>' param.cpp

make bsmap
ln -s /tmp/bsmap-2.74/bsmap /usr/local/bin/

docker cp /home/xinhe/Projects/Sargasso/tests/data/raw_reads/bisulfite_human_pe_R1.fastq.gz test_bsmap:/tmp/
docker cp /home/xinhe/Projects/Sargasso/tests/data/raw_reads/bisulfite_human_pe_R2.fastq.gz test_bsmap:/tmp/
docker cp /home/xinhe/Projects/Sargasso/tests/data/raw_reads/bisulfite_human_se.fastq.gz test_bsmap:/tmp/

bsmap -H -p 20 -a bisulfite_human_pe_R1_clean.fastq.gz -b bisulfite_human_pe_R1_clean.fastq.gz -d human_primary_assembly.fa -o pe.sam > pe.log 2>&1 &
bsmap -H -p 20 -a bisulfite_human_se_clean.fastq.gz -d human_primary_assembly.fa -o pe.sam > pe.log 2>&1 
```
- pair-end reads are not processed correctly. Got a <terminate called after throwing an instance of 'std::out_of_range'> error.
- The read ids are truncated. Similar problem has been ask [here](http://seqanswers.com/forums/archive/index.php/t-18045.html) and [here](https://github.com/BenLangmead/bowtie2/issues/184)
- **After removing the space from read_name, bsmap works!**

### Checking BSMAPz
[code](https://github.com/zyndagj/BSMAPz)
```bash
docker run -it --mount src=/srv,target=/srv,type=bind,readonly --name test_bsmapz  sidb_base:1.4.0 bash
cd /tmp && git clone https://github.com/zyndagj/BSMAPz.git
cd BSMAPz && make bsmapz

```

- ~~works but all the read ids are removed in the output file.~~ see above

---

### checking 
- [paper](https://arxiv.org/pdf/1401.1129.pdf)
- [code](https://github.com/brentp/bwa-meth)

---
### Checking bsmooth
- [paper](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2012-13-10-r83)
- [R code](https://bioconductor.org/packages/release/bioc/vignettes/bsseq/inst/doc/bsseq.html)
- [BSmooth aligner suit](https://github.com/BenLangmead/bsmooth-align)
  - The R code is post-aligner methylation measurements
  - The aligner suit provides two modes, three-letter and wildcard. three-letter use bowtie2 while wildcard (following BSMAP, but does not support gapped alignment or paired-end alignment) use Merman. 
  - A disadvantage is that it does not straightforwardly handle 'colorspace' reads from the SOLiD sequencing instrument. For this reason, BSmooth implements two alignment algorithms... 
  - developed for SOLiD colorspace bisulfite reads

```bash
docker run -it --mount src=/srv,target=/srv,type=bind,readonly --name test_bsmooth sidb_base:1.4.0 bash
cd /tmp
git clone https://github.com/BenLangmead/bsmooth-align.git
export BSMOOTH_HOME='/tmp/bsmooth-align'
cp /srv/data/genome/human/ensembl-95/human_primary_assembly.fa .

perl ./bsmooth-align/bin/bswc_bowtie2_index.pl --name=human_index human_primary_assembly.fa

```

---
### Checking bismark
We decided to try the bismark program. It is one of the most cited tools for bisulfite sequencing analysis, and it is still actively being maintained. 

```bash
docker run -it --mount src=/srv,target=/srv,type=bind,readonly --name test_bismark sidb_base:1.4.0 bash
cd /tmp
wget https://www.bioinformatics.babraham.ac.uk/projects/bismark/bismark_v0.21.0.tar.gz -O /tmp/bismark.tar.gz
tar -xf /tmp/bismark.tar.gz -C /opt && rm /tmp/bismark.tar.gz
ln -s /opt/bismark_v0.21.0/bismark /usr/local/bin/
ln -s /opt/bismark_v0.21.0/bismark_genome_preparation /usr/local/bin/
ln -s /opt/bismark_v0.21.0/bismark_methylation_extractor /usr/local/bin/
cp /srv/data/genome/human/ensembl-95/human_primary_assembly.fa .
wget https://www.bioinformatics.babraham.ac.uk/projects/bismark/test_data.fastq -O /tmp/test_data.fastq


bismark_genome_preparation --bowtie2 --parallel 10 /tmp
bismark --bowtie2 -p 4 /tmp test_data.fastq
bismark_methylation_extractor -s --comprehensive test_data_bismark_bt2.sam

bismark_genome_preparation --bowtie2 --parallel 10 BISULFITE_indices/


```

- It turns out the Bismark only include unique mapping due to [this](http://seqanswers.com/forums/showthread.php?t=25298) reason. This seems to be a bit problematic because Sargasso uses multi-map during its separation decesion making. 


---

We can try implement the mapping ourself. 
- bs_genome
- bs_read
- bowtie2
- use read_id to map bs_read back to the origin read

bismark_genome_preparation script from bismark creates two bowtie2 genome indexed, C->T and G->A. We need to write scripts to:
1. convert original reads to bs_reads
2. convert mapped bs_read back to original reads.


</details>



---
### questions:
- bisulfite treatment reduces the sequence complexity, which makes the read more likely to map to multiple locations. How is this affect the separation? 

### todos:
- check bowtie2 default behaviour RE multimap (-a -k)
- find out why PE alignment rate is so low in bsmap , check --unmapped reads
- go ahead with bismark in Sargasso for a test case
- go ahead with bsmap in Sargasso for a test case