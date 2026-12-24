# Methodology

## Project Title
Comparative Genomic Analysis of Antibiotic Resistance in *Escherichia coli*

## 1. Study Design

This study compares the genome assembly, genome annotation and predicted antimicrobial resistance determinants of two *Escherichia coli* strains:

- Reference strain: *E. coli* K-12 MG1655
- Clinical isolate: *E. coli* 2026HL-01765

The reference genome was used as a comparison baseline. The clinical isolate was selected to investigate its predicted AMR-associated genetic features.

## 2. Data Collection

### Reference genome
- Organism: *Escherichia coli* K-12 MG1655
- NCBI Assembly accession: GCA_000005845.2
- Genome format: FASTA

### Clinical isolate
- Isolate ID: 2026HL-01765
- BioSample: SAMN66405534
- SRA Experiment: SRX36798724
- SRA Run: SRR42545604
- Sequencing platform: Illumina NextSeq 1000
- Sequencing type: Paired-end whole-genome sequencing

## 3. Quality Control of Sequencing Reads

FastQC was used to assess the quality of the clinical isolate's paired-end sequencing reads.

The forward and reverse reads were examined separately for sequencing quality, GC content, sequence length, adapter content and other quality indicators.

## 4. Genome Assembly

SPAdes was used to perform de novo genome assembly of the clinical isolate's paired-end sequencing reads.

The resulting assembly was used for downstream genome quality assessment and annotation.

## 5. Genome Assembly Assessment

QUAST was used to evaluate the genome assemblies.

The following parameters were examined:

- Total assembly length
- Number of contigs
- Largest contig
- N50 and N90
- GC content
- Number of ambiguous bases

Both the reference genome and clinical isolate assembly were assessed.

## 6. Genome Annotation

Prokka was used for genome annotation.

The annotation outputs included:
- Coding sequences (CDS)
- Ribosomal RNA (rRNA)
- Transfer RNA (tRNA)
- Transfer-messenger RNA (tmRNA)
- Repeat regions

## 7. Antimicrobial Resistance Screening

AMRFinderPlus was used to identify known antimicrobial resistance-associated genes and point mutations.

The analysis was performed on both strains using the available Prokka nucleotide sequence output.

The detected determinants were examined and grouped according to their associated antimicrobial resistance categories.

## 8. Comparative Analysis

The two strains were compared using:

- Genome assembly statistics
- Genome annotation features
- Predicted antimicrobial resistance determinants

The results were interpreted to identify differences between the reference strain and the clinical isolate.

## 9. Tools and Platforms

| Tool | Purpose |
|---|---|
| NCBI SRA | Sequencing data retrieval |
| Galaxy | Bioinformatics workflow platform |
| FastQC | Read quality assessment |
| SPAdes | De novo genome assembly |
| QUAST | Genome assembly assessment |
| Prokka | Genome annotation |
| AMRFinderPlus | AMR determinant identification |

## 10. Study Limitations

- The reference strain MG1655 is a laboratory reference strain and not a clinical resistant isolate.
- The clinical isolate assembly is a draft assembly.
- AMRFinderPlus results represent genotype-based predictions.
- Genotypic detection does not independently confirm phenotypic antibiotic resistance.
- Phenotypic antibiotic susceptibility testing (AST) was not available as part of this analysis.

