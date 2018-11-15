# Testing data (single species data) 
- https://www.ncbi.nlm.nih.gov/gds/?term=brain+chip-seq
- https://www.ncbi.nlm.nih.gov/sra/?term=ChIP-Seq+PAIRED

find sample [here](https://www.ncbi.nlm.nih.gov/sra?term=(ChIP-Seq+SINGLE+human)+AND+%22Homo+sapiens%22%5Borgn%5D+AND+(cluster_public%5Bprop%5D+AND+%22biomol+dna%22%5BProperties%5D)&cmd=DetailsSearch) and use
```bash
fastq-dump --split-3 SRR8060720
```
# Sample used:
<details><summary>samples</summary>

- human1_pe_SRR7968960_1.fastq
- human1_pe_SRR7968960_2.fastq
- human2_pe_SRR7968966_1.fastq
- human2_pe_SRR7968966_2.fastq
- mouse1_pe_ERR2721212_1.fastq
- mouse1_pe_ERR2721212_2.fastq
- mouse2_pe_SRR7873409_1.fastq
- mouse2_pe_SRR7873409_2.fastq
- human1_se_SRR8060720.fastq
- human2_se_SRR8084618.fastq
- mouse1_se_SRR8098518.fastq
- mouse2_se_SRR8100057.fastq

</details>

# Results:

<details><summary>multiqc table</summary>

type | strategy | sample | species | % Assigned | M Assigned
-- | -- | -- | -- | -- | --
pe | conservative | human_1 | human | 70.30% | 22.50
pe | best | human_1 | human | 97.90% | 31.30
pe | recall | human_1 | human | 98.80% | 31.60
pe | permissive | human_1 | human | 99.90% | 31.90
pe | conservative | human_1 | mouse | 0.00% | 0.00
pe | best | human_1 | mouse | 6.20% | 0.00
pe | recall | human_1 | mouse | 8.20% | 0.00
pe | permissive | human_1 | mouse | 15.20% | 0.00
pe | conservative | human_2 | human | 73.30% | 17.60
pe | best | human_2 | human | 97.90% | 23.50
pe | recall | human_2 | human | 98.70% | 23.70
pe | permissive | human_2 | human | 99.90% | 24.00
pe | conservative | human_2 | mouse | 0.60% | 0.00
pe | best | human_2 | mouse | 3.80% | 0.00
pe | recall | human_2 | mouse | 6.40% | 0.00
pe | permissive | human_2 | mouse | 15.40% | 0.00
pe | conservative | mouse_1 | human | 2.00% | 0.00
pe | best | mouse_1 | human | 9.20% | 0.00
pe | recall | mouse_1 | human | 11.90% | 0.00
pe | permissive | mouse_1 | human | 16.70% | 0.00
pe | conservative | mouse_1 | mouse | 71.80% | 8.40
pe | best | mouse_1 | mouse | 93.30% | 10.90
pe | recall | mouse_1 | mouse | 96.50% | 11.30
pe | permissive | mouse_1 | mouse | 99.70% | 11.60
pe | conservative | mouse_2 | human | 0.20% | 0.00
pe | best | mouse_2 | human | 7.30% | 0.00
pe | recall | mouse_2 | human | 8.50% | 0.00
pe | permissive | mouse_2 | human | 9.70% | 0.00
pe | conservative | mouse_2 | mouse | 67.00% | 19.70
pe | best | mouse_2 | mouse | 92.70% | 27.20
pe | recall | mouse_2 | mouse | 96.90% | 28.50
pe | permissive | mouse_2 | mouse | 100.00% | 29.40
se | conservative | human_1 | human | 63.20% | 22.70
se | best | human_1 | human | 96.60% | 34.70
se | recall | human_1 | human | 96.80% | 34.80
se | permissive | human_1 | human | 99.80% | 35.80
se | conservative | human_1 | mouse | 4.80% | 0.00
se | best | human_1 | mouse | 8.80% | 0.00
se | recall | human_1 | mouse | 10.00% | 0.00
se | permissive | human_1 | mouse | 12.50% | 0.10
se | conservative | human_2 | human | 67.20% | 25.30
se | best | human_2 | human | 95.20% | 35.90
se | recall | human_2 | human | 97.40% | 36.70
se | permissive | human_2 | human | 99.80% | 37.60
se | conservative | human_2 | mouse | 0.10% | 0.00
se | best | human_2 | mouse | 4.10% | 0.00
se | recall | human_2 | mouse | 5.20% | 0.00
se | permissive | human_2 | mouse | 9.70% | 0.00
se | conservative | mouse_1 | human | 1.20% | 0.00
se | best | mouse_1 | human | 2.50% | 0.00
se | recall | mouse_1 | human | 3.40% | 0.00
se | permissive | mouse_1 | human | 4.10% | 0.00
se | conservative | mouse_1 | mouse | 68.80% | 17.10
se | best | mouse_1 | mouse | 93.60% | 23.20
se | recall | mouse_1 | mouse | 97.80% | 24.30
se | permissive | mouse_1 | mouse | 99.50% | 24.70
se | conservative | mouse_2 | human | 1.00% | 0.00
se | best | mouse_2 | human | 13.00% | 0.20
se | recall | mouse_2 | human | 13.50% | 0.20
se | permissive | mouse_2 | human | 18.30% | 0.30
se | conservative | mouse_2 | mouse | 59.60% | 24.90
se | best | mouse_2 | mouse | 90.60% | 37.90
se | recall | mouse_2 | mouse | 90.90% | 38.00
se | permissive | mouse_2 | mouse | 99.00% | 41.40

</details>



