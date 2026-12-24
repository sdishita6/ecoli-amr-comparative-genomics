# Comparative Genomic Analysis of Antibiotic Resistance in *Escherichia coli*

## Project Overview

This project investigates genomic differences and predicted antimicrobial resistance (AMR) determinants between the reference strain *Escherichia coli* K-12 MG1655 and clinical isolate 2026HL-01765 using bioinformatics tools.

The study includes sequencing read quality assessment, genome assembly, assembly quality evaluation, genome annotation and AMR determinant screening.

## Objectives

- Assess the quality of clinical isolate sequencing reads.
- Assemble the clinical isolate genome.
- Evaluate genome assembly characteristics.
- Annotate genomic features in both strains.
- Identify known AMR-associated genes and point mutations.
- Compare the genomic and predicted AMR profiles of both strains.

## Study Samples

| Parameter | Reference strain | Clinical isolate |
|---|---|---|
| Organism | *E. coli* K-12 MG1655 | *E. coli* |
| Isolate ID | MG1655 | 2026HL-01765 |
| NCBI Assembly | GCA_000005845.2 | Not specified here |
| BioSample | — | SAMN66405534 |
| SRA Run | — | SRR42545604 |

## Bioinformatics Workflow

1. Sequencing data retrieval from NCBI SRA.
2. Read quality assessment using FastQC.
3. De novo genome assembly using SPAdes.
4. Assembly quality assessment using QUAST.
5. Genome annotation using Prokka.
6. AMR determinant screening using AMRFinderPlus.
7. Comparative analysis and interpretation.

## Key Results

### Genome Assembly

| Parameter | Reference | Clinical isolate |
|---|---:|---:|
| Assembly length | 4,641,652 bp | 4,877,260 bp |
| Contigs ≥500 bp | 1 | 94 |
| Largest contig | 4,641,652 bp | 372,977 bp |
| N50 | 4,641,652 bp | 180,829 bp |
| GC content | 50.79% | 50.52% |

### Genome Annotation

| Feature | Reference | Clinical isolate |
|---|---:|---:|
| CDS | 4,305 | 4,521 |
| rRNA | 22 | 8 |
| tRNA | 88 | 72 |
| tmRNA | 1 | 1 |
| Repeat regions | 2 | 2 |

### AMR Screening

- Reference strain: No matching AMR determinants detected under the selected analysis settings.
- Clinical isolate: 21 AMRFinderPlus result records detected.

Some identified determinants include `blaNDM-5`, `blaCMY-2`, `blaTEM-1`, `tet(B)`, `sul1`, `gyrA_D87N` and `gyrA_S83L`.

These results represent predicted genetic determinants and do not establish phenotypic antibiotic resistance.

## Tools Used

| Tool | Application |
|---|---|
| NCBI SRA | Sequencing data retrieval |
| Galaxy | Bioinformatics workflow |
| FastQC | Read quality assessment |
| SPAdes | Genome assembly |
| QUAST | Assembly assessment |
| Prokka | Genome annotation |
| AMRFinderPlus | AMR screening |

ecoli-amr-comparative-genomics/
│
├── data/
│   ├── GCA_000005845.2_ASM584v2_genomic.fna
│   └── README.md
│
├── docs/
│   ├── README.md
│   ├── methodology.md
│   ├── comparative_analysis.md
│   ├── references.md
│   ├── final_scientific_report.md
│   ├── Figure1_bioinformatics_workflow.png
│   ├── Figure2_genome_length_comparison.png
│   └── Figure3_AMR_determinants.png
│
└── result/
    ├── amr/
    ├── fastqc/
    ├── prokka/
    └── quast/

## Limitations

- MG1655 is a laboratory reference strain, not a clinical resistant isolate.
- The clinical isolate assembly is a draft assembly.
- AMRFinderPlus findings are genotype-based predictions.
- Phenotypic antibiotic susceptibility testing (AST) was not available.
- A no-hit AMRFinderPlus result does not prove complete antibiotic susceptibility.

## Conclusion

This comparative genomic analysis identified differences in genome assembly characteristics, predicted genomic features and AMR-associated genetic determinants between the reference strain and clinical isolate.

The results demonstrate the application of bioinformatics tools in investigating antimicrobial resistance at the genomic level.


## Project Status

Genome assembly, quality assessment, genome annotation, and antimicrobial resistance gene detection have been completed for the selected reference strain and clinical E. coli isolate.

Comparative genomic analysis and scientific documentation have been prepared.

AMR findings represent genomic predictions and do not establish phenotypic antibiotic susceptibility.

