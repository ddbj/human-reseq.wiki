
# Human Re-sequencing Data Analysis

This repository includes several workflows written in Common Workflow Language (CWL) for human resequence data analysis. Before running this workflow, please read [GATK3 license](https://software.broadinstitute.org/gatk/about/license.html), especially for non-academic users. 

## Preparation for running workflows
<details><summary>Server recommendations</summary><div>

- Memory ≥ 64GB
- #. Threads ≥ 16
- Disk space ≥ 4TB
</div></details>

<details><summary>Install software</summary><div>

- Install CWL execution engine on your server. We tested our workflows on cwltool (version 1.0.20181217162649). 
</div></details>

<details><summary>Data required to run workflows</summary><div>

- Reference genome data and index files
  - hs37d5.fa
  - hs37d5.fa.amb
  - hs37d5.fa.ann
  - hs37d5.fa.bwt
  - hs37d5.fa.pac
  - hs37d5.fa.sa
  - hs37d5.fa.dict
  - hs37d5.fa.fai
  - hs37d5.fa.autosomal.interval_list
  - hs37d5.fa.chrX.interval_list
  - hs37d5.fa.chrY.interval_list
- Reference genome data with masking XTR region and index files
  - hs37d5_PAR3.fa
  - hs37d5_PAR3.fa.amb
  - hs37d5_PAR3.fa.ann
  - hs37d5_PAR3.fa.bwt
  - hs37d5_PAR3.fa.pac
  - hs37d5_PAR3.fa.sa
  - hs37d5_PAR3.fa.dict
  - hs37d5_PAR3.fa.fai  

We will create download site to provide these data in near future.
</div></details>

# From FastQ file(s) to a BAM file

## Workflows/fastqPE2bam.cwl
- This workflow takes as input paired-end (PE) fastq files and outputs a BAM file.
- PE fastq files are mapped onto a human reference genome using BWA MEM (version 0.7.12), which outputs a SAM file.
- Then, the SAM file is sorted and converted into BAM file using picard SortSam command (version 2.10.6).

<details><summary>Usage example</summary><div>

```
$ cwltool Workflows/fastqPE2bam.cwl <job-file>
```
</div></details>

<details><summary>Job file example</summary><div>

```
reference:
    class: File
    format: http://edamontology.org/format_1929
    path: ../../human-reseq.REF/hs37d5.fa
RG_ID: ERR034597 # type "string"
RG_PL: ILLUMINA # type "string"
RG_PU: ERR034597 # type "string"
RG_LB: ERR034597 # type "string"
RG_SM: NA18942 # type "string"
fq1:
    class: File
    path: ../../human-reseq.DATA/ERR034597_1.fastq
    format: http://edamontology.org/format_1930
fq2:
    class: File
    path: ../../human-reseq.DATA/ERR034597_2.fastq
    format: http://edamontology.org/format_1930
nthreads: 16 # type "int"
outprefix: ERR034597 # type "string"
```
</div></details>

<details><summary>Input parameters specified in job file</summary><div>

- reference (type "File")
  - Specify FASTA file for reference genome sequence that are used in mapping. Index files (.amb / .ann / .bwt / .pac / .sa) created by BWA are needed. 

- RG_ID (type "string")
  - Specify read group identifier. 

- RG_PL (type "string")
  - Specify read group platform/technology. 

- RG_PU (type "string")
  - Specify read group platform unit.

- RG_LB (type "string")
  - Specify read group library identifier.

- RG_SM (type "string")
  - Specify read group sample identifier.

- fq1 (type "File")
  - Specify FASTQ file of one of paired-end reads.

- fq2 (type "File")
  - Specify FASTQ file of one of paired-end reads.

- nthreads (type "int")
  - Specify the number of threads to be used.

- outprefix (type "string")
  - Specify output prefix. 

See [Sequence Alignment/Map Format Specification](http://samtools.github.io/hts-specs/SAMv1.pdf) for details of read group description
</div></details>

<details><summary>Steps in this workflow</summary><div>

- bwa mem (Version 0.7.12)
- picard SortSam (Version 2.10.6)
</div></details>

<details><summary>Output files</summary><div>

Output of this workflow includes the following files:

- <outprefix>.sam
  - Results of mapping onto human reference genome in SAM format.

- <outprefix>.bam
  - Results of mapping onto human reference genome in BAM format.

</div></details>


## Workflows/fastqSE2bam.cwl
- This workflow takes as input a single-end (SE) fastq file and outputs a BAM file.
- SE fastq file is mapped onto a human reference genome using BWA MEM (version 0.7.12), which outputs a SAM file.
- Then, the SAM file is sorted and converted into BAM file using picard SortSam command (version 2.10.6).

<details><summary>Usage example</summary><div>

```
$ cwltool Workflows/fastqSE2bam.cwl <job-file>
```
</div></details>

<details><summary>Job file example</summary><div>

```
reference:
    class: File
    format: http://edamontology.org/format_1929
    path: ../../human-reseq.REF/hs37d5.fa
RG_ID: ERR034597 # type "string"
RG_PL: ILLUMINA # type "string"
RG_PU: ERR034597 # type "string"
RG_LB: ERR034597 # type "string"
RG_SM: NA18942 # type "string"
fq:
    class: File
    path: ../../human-reseq.DATA/ERR034597_1.fastq
    format: http://edamontology.org/format_1930
nthreads: 16 # type "int"
outprefix: ERR034597 # type "string"
```
</div></details>

<details><summary>Input parameters specified in job file</summary><div>

- reference (type "File")
  - Specify FASTA file for reference genome sequence that are used in mapping. Index files (.amb / .ann / .bwt / .pac / .sa) created by BWA are needed. 

- RG_ID (type "string")
  - Specify read group identifier. 

- RG_PL (type "string")
  - Specify read group platform/technology. 

- RG_PU (type "string")
  - Specify read group platform unit.

- RG_LB (type "string")
  - Specify read group library identifier.

- RG_SM (type "string")
  - Specify read group sample identifier.

- fq (type "File")
  - Specify FASTQ file of single-end reads.

- nthreads (type "int")
  - Specify the number of threads to be used.

- outprefix (type "string")
  - Specify output prefix. 

See [Sequence Alignment/Map Format Specification](http://samtools.github.io/hts-specs/SAMv1.pdf) for details of read group description
</div></details>

<details><summary>Steps in this workflow</summary><div>

- bwa mem (Version 0.7.12)
- picard SortSam (Version 2.10.6)
</div></details>

<details><summary>Output files</summary><div>

Output of this workflow includes the following files:

- <outprefix>.sam
  - Results of mapping onto human reference genome in SAM format.

- <outprefix>.bam
  - Results of mapping onto human reference genome in BAM format.

</div></details>
