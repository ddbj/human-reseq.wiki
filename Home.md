
# Human Re-sequencing Data Analysis

This repository includes several workflows written in Common Workflow Language (CWL) for human resequence data analysis. Before running this workflow, please read GATK3 license, especially for non-academic users. https://software.broadinstitute.org/gatk/about/license.html

## Preparation for running workflows
- Server recommendations
  - Memory ≥ 64GB
  - #. Threads ≥ 16
  - Disk space ≥ 4TB
- Install CWL execution engine on your server. We tested our workflows on cwltool (version 1.0.20181217162649). 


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
    path: <font color="Tomato">../../human-reseq.REF/hs37d5.fa</font>
RG_ID: <font color="Tomato">small.ERR034597</font> # type "string"
RG_PL: ILLUMINA # type "string"
RG_PU: small.ERR034597 # type "string"
RG_LB: small.ERR034597 # type "string"
RG_SM: NA18942 # type "string"
fq1:
    class: File
    path: ../../human-reseq.DATA/small.ERR034597_1.fastq
    format: http://edamontology.org/format_1930
fq2:
    class: File
    path: ../../human-reseq.DATA/small.ERR034597_2.fastq
    format: http://edamontology.org/format_1930
nthreads: 16 # type "int"
outprefix: small.ERR034597 # type "string"
```

- reference (type "File")
  - Specify FASTA file for reference genome sequence that are used in mapping. Index files (.amb / .ann / .bwt / .pac / .sa) created by BWA are needed. 

- RG_ID (type "string")
  - Specify read group identifier. See [Sequence Alignment/Map Format Specification](http://samtools.github.io/hts-specs/SAMv1.pdf) for detail.
</div></details>