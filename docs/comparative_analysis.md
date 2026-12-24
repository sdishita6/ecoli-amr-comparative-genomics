# Comparative Genomic Analysis of Antibiotic Resistance in *Escherichia coli*

## 1. Introduction

This study compares the genome assembly characteristics, annotation features and predicted antimicrobial resistance determinants of *Escherichia coli* K-12 MG1655 and clinical isolate 2026HL-01765.

The objective is to investigate genomic differences and identify known AMR-associated genetic determinants in the clinical isolate.

## 2. Genome Assembly Comparison

Genome assembly quality was assessed using QUAST.

| Parameter | Reference MG1655 | Clinical isolate 2026HL-01765 |
|---|---:|---:|
| Total assembly length (all contigs) | 4,641,652 bp | 4,877,260 bp |
| Contigs (all sizes) | 1 | 255 |
| Contigs ≥500 bp | 1 | 94 |
| Largest contig | 4,641,652 bp | 372,977 bp |
| N50 | 4,641,652 bp | 180,829 bp |
| N90 | 4,641,652 bp | 42,941 bp |
| GC content | 50.79% | 50.52% |
| N bases | 0 | 700 |

### Interpretation

The reference genome is a single-contig assembly, whereas the clinical isolate is represented by multiple contigs.

The clinical isolate has a larger total assembly length and a lower N50 value than the reference genome. This reflects the difference between a complete reference genome and a fragmented draft assembly.

The GC contents of both assemblies are relatively similar.

## 3. Genome Annotation Comparison

Prokka was used to predict genomic features.

| Feature | Reference MG1655 | Clinical isolate 2026HL-01765 |
|---|---:|---:|
| Contigs | 1 | 149 |
| Genome bases | 4,641,652 | 4,862,193 |
| CDS | 4,305 | 4,521 |
| rRNA | 22 | 8 |
| tRNA | 88 | 72 |
| tmRNA | 1 | 1 |
| Repeat regions | 2 | 2 |

### Interpretation

The clinical isolate has more predicted coding sequences than the reference strain.

The predicted rRNA and tRNA counts are lower in the clinical isolate annotation. Differences in assembly completeness and fragmentation may affect the detection of genomic features.

These are annotation predictions and should not automatically be interpreted as confirmed biological gains or losses.

## 4. Antimicrobial Resistance Screening

AMRFinderPlus was used to identify known AMR-associated genes and point mutations.

### Reference strain: MG1655

No matching AMR determinants were detected under the selected database and analysis settings.

### Clinical isolate: 2026HL-01765

A total of 21 AMRFinderPlus result records were detected.

Major acquired resistance-associated genes included:

- blaNDM-5
- blaCMY-2
- blaTEM-1
- blaOXA-1
- tet(B)
- sul1
- dfrA12
- dfrA17
- aadA2
- aadA5
- aac(3)-IId
- aac(6')-Ib-cr5
- ble

Resistance-associated point mutations and markers included:

- gyrA_D87N
- gyrA_S83L
- parC_S80I
- parE_S458A
- ftsI_N337NYRIN
- cirA_W414Ter
- ompC_R195L

The additional determinant qacEdelta1 was also detected and is associated with quaternary ammonium compound-related stress response.

### Interpretation

The clinical isolate showed multiple known AMR-associated genetic determinants, while no matching determinants were detected in the reference strain under the selected settings.

The detected genes and mutations are associated with different antimicrobial classes, including beta-lactams, carbapenems, aminoglycosides, tetracyclines, quinolones and sulfonamides.

These findings indicate a difference in the predicted AMR genotypes of the two strains.

## 5. Overall Findings

The comparative analysis identified three major observations:

1. The reference genome has a single-contig assembly, while the clinical isolate has a fragmented draft assembly.
2. Prokka predicted differences in coding sequences and RNA features between the two strains.
3. AMRFinderPlus identified multiple AMR-associated determinants in the clinical isolate but no matching hits in the reference strain under the selected settings.

## 6. Limitations

- The reference strain MG1655 is a laboratory strain and is not a clinical AMR-resistant isolate.
- The clinical isolate genome is a draft assembly.
- AMRFinderPlus results are based on known genetic determinants and database matching.
- The detection of resistance-associated genes does not prove phenotypic resistance.
- No antibiotic susceptibility testing (AST) results were available for this study.
- Further validation is required to establish the actual antibiotic susceptibility profile.

## 7. Conclusion

This study demonstrates how comparative genomics and bioinformatics tools can be used to investigate genomic features and predicted antimicrobial resistance determinants in *Escherichia coli*.

The clinical isolate 2026HL-01765 showed multiple AMR-associated genetic determinants compared with the reference strain MG1655. The findings provide a basis for further investigation of antimicrobial resistance using genomic and phenotypic approaches.

