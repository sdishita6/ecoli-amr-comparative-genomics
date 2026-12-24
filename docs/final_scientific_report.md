# Comparative Genomic Analysis of Antibiotic Resistance in *Escherichia coli*

**A Bioinformatics-Based Research Project**

**Researcher:** Dishita Sanyal  
**Programme:** B.Tech Bioinformatics  
**Institution:** Amity University Rajasthan, Jaipur

---

## Abstract

Antimicrobial resistance (AMR) is a major global health concern that reduces the effectiveness of antibiotics against bacterial infections. This study presents a comparative genomic analysis of *Escherichia coli* using a reference laboratory strain, *E. coli* K-12 MG1655, and a clinical isolate, 2026HL-01765.

The study involved whole-genome sequencing data retrieval, quality assessment, genome assembly, assembly evaluation, genome annotation, and antimicrobial resistance determinant identification. The clinical isolate was analysed using FastQC, SPAdes, QUAST, Prokka, and AMRFinderPlus. The reference genome was also evaluated and annotated to provide a comparative baseline.

A total of 21 result entries were identified, including antibiotic resistance-associated determinants and one biocide/stress-associated determinant (qacEdelta1).

The findings demonstrate the application of comparative genomics for identifying potential antimicrobial resistance determinants in bacterial genomes. These genomic predictions require phenotypic validation through antibiotic susceptibility testing.

## 1. Introduction

*Escherichia coli* is a Gram-negative bacterium commonly found in the intestinal microbiota of humans and animals. Although many strains are harmless, certain strains can cause urinary tract infections and other infections.

Antimicrobial resistance occurs when bacteria develop mechanisms that reduce or eliminate the effectiveness of antimicrobial drugs.

Resistance may develop through:
- Antibiotic-inactivating enzymes.
- Alteration of antibiotic target sites.
- Reduced membrane permeability.
- Active efflux of antibiotics.
- Acquisition of resistance genes through horizontal gene transfer.

Whole-genome sequencing and bioinformatics tools allow researchers to identify resistance-associated genes and mutations directly from bacterial genomic data.

### Aim

To perform comparative genomic analysis of a reference *E. coli* strain and a clinical isolate to identify genomic features and potential antimicrobial resistance determinants.

### Objectives

1. Retrieve the reference genome and clinical isolate sequencing data.
2. Assess the quality of sequencing reads.
3. Perform de novo genome assembly of the clinical isolate.
4. Evaluate genome assembly quality using QUAST.
5. Annotate genomic sequences using Prokka.
6. Identify antimicrobial resistance-associated genes and mutations using AMRFinderPlus.
7. Compare the findings between the reference strain and clinical isolate.

## 2. Materials and Methods

### 2.1 Selection of bacterial strains

Two *E. coli* genomes were selected.

| Parameter | Reference strain | Clinical isolate |
|---|---|---|
| Strain | K-12 MG1655 | 2026HL-01765 |
| NCBI Assembly | GCA_000005845.2 | Clinical sequencing data |
| BioSample | — | SAMN66405534 |
| SRA Run | — | SRR42545604 |
| Source | Laboratory reference strain | Human urine sample |

The reference strain was used as a genomic baseline, while the clinical isolate was selected for antimicrobial resistance analysis.

### 2.2 Sequencing data retrieval

The clinical isolate sequencing data were retrieved from the NCBI Sequence Read Archive (SRA).

- SRA Experiment: SRX36798724
- SRA Run: SRR42545604
- Sequencing platform: Illumina NextSeq 1000
- Sequencing type: Paired-end whole-genome sequencing
- Total spots: 1,435,430
- Total bases: Approximately 428.6 million

The paired-end FASTQ files were obtained for downstream analysis.

### 2.3 Quality assessment using FastQC

FastQC was used to evaluate the quality of forward and reverse sequencing reads.

The assessment included:
- Per-base sequence quality.
- Per-sequence quality.
- GC content.
- Sequence length distribution.
- Sequence duplication.
- Adapter contamination.
- Overrepresented sequences.

The forward reads showed predominantly good quality. Some warning and failure flags were observed in the reverse-read report, including sequence-content and GC-related warnings. These were considered during interpretation.

### 2.4 Genome assembly using SPAdes

The paired-end sequencing reads were assembled using SPAdes to generate a draft genome assembly.

The resulting assembly consisted of multiple contigs and was used for subsequent assembly assessment and annotation.

### 2.5 Assembly evaluation using QUAST

QUAST (Quality Assessment Tool for Genome Assemblies) was used to evaluate the genome assembly.

The following parameters were assessed:
- Total assembly length.
- Number of contigs.
- Largest contig.
- N50 and N90.
- L50 and L90.
- GC content.
- Number of ambiguous bases.

### 2.6 Genome annotation using Prokka

Prokka was used for structural and functional annotation of the reference and clinical genome sequences.

The annotation included identification of:
- Coding sequences (CDS).
- Ribosomal RNA (rRNA).
- Transfer RNA (tRNA).
- Transfer-messenger RNA (tmRNA).
- Other genomic features.

### 2.7 Antimicrobial resistance analysis using AMRFinderPlus

AMRFinderPlus was used to identify antimicrobial resistance-associated genes and point mutations.

The reference and clinical isolate annotations were analysed separately.

The results were interpreted as genotypic predictions rather than direct evidence of phenotypic antibiotic resistance.

## 3. Results

### 3.1 Reference genome analysis

The reference genome *E. coli* K-12 MG1655 (GCA_000005845.2) was analysed using QUAST.

**QUAST results**

| Parameter | Result |
|---|---:|
| Total genome length | 4,641,652 bp |
| Number of contigs | 1 |
| Largest contig | 4,641,652 bp |
| N50 | 4,641,652 bp |
| N90 | 4,641,652 bp |
| GC content | 50.79% |
| N bases | 0 |

**Prokka annotation results**

| Feature | Number |
|---|---:|
| Contigs | 1 |
| Bases | 4,641,652 |
| CDS | 4,305 |
| rRNA | 22 |
| tRNA | 88 |
| tmRNA | 1 |
| Repeat regions | 2 |

### 3.2 Clinical isolate genome assembly analysis

The clinical isolate 2026HL-01765 was assembled using SPAdes and evaluated using QUAST.

**QUAST results**

| Parameter | Result |
|---|---:|
| Total length (all contigs) | 4,877,260 bp |
| Total length (contigs ≥500 bp) | 4,846,228 bp |
| Number of contigs (all sizes) | 255 |
| Number of contigs (≥500 bp) | 94 |
| Largest contig | 372,977 bp |
| N50 | 180,829 bp |
| N90 | 42,941 bp |
| L50 | 9 |
| L90 | 30 |
| GC content | 50.52% |
| N bases | 700 |

The assembly represented a draft genome consisting of multiple contigs rather than a complete chromosome.

**Prokka annotation results**

| Feature | Number |
|---|---:|
| Contigs | 149 |
| Bases | 4,862,193 |
| CDS | 4,521 |
| rRNA | 8 |
| tRNA | 72 |
| tmRNA | 1 |
| Repeat regions | 2 |

Prokka was configured with a minimum contig length of 200 bp, whereas the QUAST report used a 500 bp threshold for its principal assembly statistics. Therefore, the reported contig counts and assembly lengths are not directly interchangeable.
The N50, N90, L50, and L90 values are based on the QUAST assembly statistics using the 500 bp minimum contig threshold.

### 3.3 Antimicrobial resistance analysis

AMRFinderPlus detected 21 result entries in the clinical isolate.

The identified determinants included:

| Resistance-associated determinant | Associated category |
|---|---|
| blaNDM-5 | Carbapenem |
| blaCMY-2 | Beta-lactam |
| blaTEM-1 | Beta-lactam |
| blaOXA-1 | Beta-lactam |
| aac(3)-IId | Aminoglycoside |
| aac(6')-Ib-cr5 | Aminoglycoside / quinolone-associated |
| aadA2 | Aminoglycoside |
| aadA5 | Aminoglycoside |
| tet(B) | Tetracycline |
| sul1 | Sulfonamide |
| dfrA12 | Trimethoprim |
| dfrA17 | Trimethoprim |
| gyrA_D87N | Quinolone-associated mutation |
| gyrA_S83L | Quinolone-associated mutation |
| parC_S80I | Quinolone-associated mutation |
| parE_S458A | Quinolone-associated mutation |
| ftsI_N337NYRIN | Beta-lactam-associated point marker |
| cirA_W414Ter | Cefiderocol-associated point marker |
| ompC_R195L | Carbapenem-associated point marker |
| ble | Bleomycin-associated determinant |
| qacEdelta1 | Quaternary ammonium compound-associated stress determinant |

The qacEdelta1 finding is a biocide/stress-associated determinant and should not be counted as an antibiotic resistance gene.
qacEdelta1 is associated with quaternary ammonium compound resistance and is classified as a stress/biocide-associated determinant rather than an antibiotic resistance gene. The ble determinant is associated with bleomycin resistance.

### 3.4 Reference strain AMR analysis

AMRFinderPlus did not detect matching antimicrobial resistance determinants in the reference strain K-12 MG1655 under the database version and settings used.

This result indicates that no matching determinants were identified by the analysis. It does not establish susceptibility to every antibiotic.

## 4. Comparative Analysis

| Feature | K-12 MG1655 | Clinical isolate 2026HL-01765 |
|---|---:|---:|
| Genome length | 4,641,652 bp | 4,877,260 bp (all contigs) |
| GC content | 50.79% | 50.52% |
| QUAST contigs (all sizes) | 1 | 255 |
| N50 | 4,641,652 bp | 180,829 bp |
| CDS (Prokka) | 4,305 | 4,521 |
| rRNA (Prokka) | 22 | 8 |
| tRNA (Prokka) | 88 | 72 |
| AMRFinderPlus matching hits | None detected | 21 entries |

The reference strain had a single-contig genome assembly, whereas the clinical isolate had a fragmented draft assembly.

The clinical isolate also showed multiple antimicrobial resistance-associated genes and point mutations that were not detected in the reference strain.

The observed differences provide a basis for further investigation of genomic variation and antimicrobial resistance in clinical *E. coli*.
Genome length values are reported using the complete reference genome length and the clinical assembly's all-contig length. Therefore, these values should be interpreted with consideration of the different assembly characteristics.

## 5. Discussion

The study demonstrates how whole-genome sequencing and bioinformatics tools can be combined to investigate antimicrobial resistance in *E. coli*.

The reference genome provided a baseline for comparison. Its complete single-contig assembly and absence of matching AMRFinderPlus hits under the selected database and analysis settings provided a baseline for comparison with the clinical isolate.

The clinical isolate showed multiple resistance-associated determinants, including blaNDM-5, blaCMY-2, blaTEM-1, and blaOXA-1. The presence of blaNDM-5 is particularly relevant because it encodes a metallo-beta-lactamase associated with carbapenem resistance.

Point mutations identified in gyrA (S83L and D87N), parC (S80I), and parE (S458A) are associated with quinolone resistance mechanisms. The identification of tet(B), sul1, and dfrA-family genes also indicates the presence of determinants associated with other antibiotic classes.

However, the presence of a resistance-associated gene or mutation does not always establish clinical resistance. Gene expression, genetic context, additional mutations, and laboratory susceptibility results can influence the actual phenotype.

The findings should therefore be interpreted as genomic evidence of potential resistance.

## 6. Limitations

1. The study used one clinical isolate and one reference strain; therefore, the findings cannot represent the entire *E. coli* population.
2. The clinical genome was a draft assembly containing multiple contigs.
3. FastQC reported some warning and failure flags in the reverse reads, although the per-base sequence quality passed. These observations should be considered when interpreting downstream results.
4. AMRFinderPlus results represent genotypic predictions.
5. Phenotypic antibiotic susceptibility testing (AST) was not available for validation.
6. The clinical Prokka summary contained generic organism labels because genus, species, and strain parameters were not specified in that run.
7. Assembly statistics from QUAST and Prokka were generated using different minimum contig-length thresholds.
8. Differences in predicted CDS counts may reflect genomic variation as well as assembly fragmentation and annotation-related difference

## 7. Conclusion

This study successfully applied a bioinformatics workflow for comparative genomic analysis of *Escherichia coli*.

The workflow included sequencing data retrieval, read quality assessment, genome assembly, assembly quality evaluation, genome annotation, and antimicrobial resistance determinant identification.

The clinical isolate 2026HL-01765 contained multiple antimicrobial resistance-associated genes and point mutations, whereas no matching AMR determinants were detected in the reference strain K-12 MG1655 using the selected AMRFinderPlus settings.

These findings demonstrate the usefulness of comparative genomics for preliminary identification of potential antimicrobial resistance determinants in bacterial genomes.

Further validation using phenotypic antibiotic susceptibility testing and additional clinical isolates would strengthen the conclusions.
The clinical isolate also contained multiple resistance-associated determinants, including blaNDM-5, blaCMY-2, blaTEM-1, and blaOXA-1, highlighting its potential multidrug resistance profile. However, phenotypic resistance remains to be confirmed through AST.

## 8. Future Scope

- Analyse additional clinical *E. coli* isolates.
- Perform phenotypic antibiotic susceptibility testing.
- Investigate plasmid-associated resistance genes.
- Study the genomic context and distribution of resistance determinants.
- Perform comparative phylogenetic analysis.
- Explore the relationship between resistance genes and bacterial evolution.

## 9. Bioinformatics Tools and Resources

| Tool / Database | Application |
|---|---|
| NCBI SRA | Sequencing data retrieval |
| NCBI Assembly | Reference genome retrieval |
| Galaxy | Bioinformatics workflow platform |
| FastQC | Sequencing quality assessment |
| SPAdes | Genome assembly |
| QUAST | Assembly quality evaluation |
| Prokka | Genome annotation |
| AMRFinderPlus | AMR gene and mutation identification |

## 10. References

1. National Center for Biotechnology Information (NCBI). NCBI Assembly Database: *Escherichia coli* K-12 MG1655, GCA_000005845.2.
2. National Center for Biotechnology Information (NCBI). Sequence Read Archive: SRR42545604.
3. Andrews, S. FastQC: A Quality Control Tool for High Throughput Sequence Data.
4. Prjibelski, A. et al. Using SPAdes De Novo Assembler. *Current Protocols in Bioinformatics*.
5. Gurevich, A. et al. QUAST: Quality Assessment Tool for Genome Assemblies. *Bioinformatics*.
6. Seemann, T. Prokka: Rapid Prokaryotic Genome Annotation. *Bioinformatics*.
7. Feldgarden, M. et al. AMRFinderPlus and the Reference Gene Catalog Facilitate Examination of the Genomic Links among Antimicrobial Resistance, Stress Response, and Virulence. *Scientific Reports*.

---

**End of Report**

---

## Scientific Figures

### Figure 1: Bioinformatics Workflow
![Bioinformatics Workflow](Figure1_bioinformatics_workflow.png)

### Figure 2: Genome Length Comparison
![Genome Length Comparison](Figure2_genome_length_comparison.png)

### Figure 3: AMR Determinants
![AMR Determinants](Figure3_AMR_determinants.png)
