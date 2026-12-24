# Prokka Annotation Results

Genome annotation was performed using Prokka through Galaxy for the reference strain *Escherichia coli* K-12 MG1655 and clinical isolate 2026HL-01765.

## 1. Reference Strain: E. coli K-12 MG1655

| Parameter | Result |
|---|---:|
| Contigs | 1 |
| Genome size | 4,641,652 bp |
| CDS | 4,305 |
| rRNA | 22 |
| tRNA | 88 |
| tmRNA | 1 |
| Repeat regions | 2 |

## 2. Clinical Isolate: 2026HL-01765

| Parameter | Result |
|---|---:|
| Contigs | 149 |
| Genome size | 4,862,193 bp |
| CDS | 4,521 |
| rRNA | 8 |
| tRNA | 72 |
| tmRNA | 1 |
| Repeat regions | 2 |

## 3. Comparative Summary

The clinical isolate assembly contains more contigs than the reference genome because it is a draft genome assembly.

The clinical isolate also shows differences in predicted coding sequences and RNA features compared with the reference strain.

These results represent genome annotation predictions and do not independently establish antibiotic resistance.

## 4. Output Files

### Reference strain
- Prokka annotation table (.tsv)
- Prokka annotation file (.gff)
- Prokka summary (.txt)
- Prokka nucleotide sequences (.fsa)
- GenBank annotation (.gbk)

### Clinical isolate 2026HL-01765
- `clinical_2026HL01765_annotation.tsv`
- `clinical_2026HL01765_annotation.gff`
- `clinical_2026HL01765_summary.txt`
- `clinical_2026HL01765_genes.fsa`

## 5. Tool

Prokka — Genome annotation tool  
Platform: Galaxy

