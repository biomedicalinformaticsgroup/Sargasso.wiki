# Testing data (single species data)
1. [Mouse samples](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE60241)
 - GSM1468703 (SRR1539524)
```bash 
wget -q ftp://ftp-trace.ncbi.nih.gov/sra/sra-instant/reads/ByRun/sra/SRR/SRR153/SRR1539524/SRR1539524.sra
fastq-dump --split-3 SRR1539524.sra 
``` 
 - GSM1468704 (SRR1539525)
```bash 
wget -q ftp://ftp-trace.ncbi.nih.gov/sra/sra-instant/reads/ByRun/sra/SRR/SRR153/SRR1539525/SRR1539525.sra
fastq-dump --split-3 SRR1539525.sra
```


2. [Human samples](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE94804)
 - GSM2483406 (SRR5247732)
```bash 
wget -q ftp://ftp-trace.ncbi.nih.gov/sra/sra-instant/reads/ByRun/sra/SRR/SRR524/SRR5247732/SRR5247732.sra &
fastq-dump --split-3 SRR5247732.sra 
``` 
 - GSM2483407 (SRR5247733)
```bash 
wget -q ftp://ftp-trace.ncbi.nih.gov/sra/sra-instant/reads/ByRun/sra/SRR/SRR524/SRR5247733/SRR5247733.sra &
fastq-dump --split-3 SRR5247733.sra
```


# Result

