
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
\```
$ cwltool Workflows/fastqPE2bam.cwl <job-file>
\```
</div></details>

