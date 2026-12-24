# QUAST Results – Comparative Genome Assembly Assessment

## Overview

Genome assembly quality assessment was performed using QUAST (Quality Assessment Tool for Genome Assemblies) through Galaxy.

Two *Escherichia coli* genomes were assessed:

1. Reference genome: *E. coli* K-12 MG1655 (GCA_000005845.2)
2. Clinical isolate: *E. coli* 2026HL-01765

## 1. Reference Genome – MG1655

| Statistic | Result |
|---|---:|
| Total genome length | 4,641,652 bp |
| Number of contigs | 1 |
| Largest contig | 4,641,652 bp |
| N50 | 4,641,652 bp |
| N90 | 4,641,652 bp |
| GC content | 50.79% |
| Number of N bases | 0 |

## 2. Clinical Isolate – 2026HL-01765

| Statistic | Result |
|---|---:|
| Total genome length (all contigs) | 4,877,260 bp |
| Total length (contigs ≥500 bp) | 4,846,228 bp |
| Number of contigs (≥500 bp) | 94 |
| Number of contigs (all sizes) | 255 |
| Largest contig | 372,977 bp |
| N50 | 180,829 bp |
| N90 | 42,941 bp |
| GC content | 50.52% |
| Number of N bases | 700 |

## 3. Comparative Analysis

| Parameter | Reference MG1655 | Clinical isolate |
|---|---:|---:|
| Genome length (all contigs) | 4,641,652 bp | 4,877,260 bp |
| Contigs ≥500 bp | 1 | 94 |
| Largest contig | 4,641,652 bp | 372,977 bp |
| N50 | 4,641,652 bp | 180,829 bp |
| GC content | 50.79% | 50.52% |
| N bases | 0 | 700 |

## 4. Interpretation

The reference genome showed a single-contig assembly with high continuity.

The clinical isolate assembly consisted of multiple contigs, indicating a more fragmented draft assembly. Its N50 value was 180,829 bp, with a total assembled length of 4,877,260 bp.

The GC content of the two genomes was relatively similar (50.79% and 50.52%).

These results describe differences in assembly characteristics and do not independently establish biological differences or antibiotic resistance.

## 5. Reports

- Reference genome: `report.html`
- Clinical isolate: `clinical_2026HL01765_quast_report.html`

## 6. Tool Information

- Tool: QUAST
- Platform: Galaxy
- Analysis: Genome assembly quality assessment
- Minimum contig size considered for standard statistics: 500 bp


