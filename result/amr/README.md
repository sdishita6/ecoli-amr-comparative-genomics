# AMRFinderPlus Results

Antimicrobial resistance (AMR) gene screening was performed using AMRFinderPlus on Galaxy for the reference strain *Escherichia coli* K-12 MG1655 and clinical isolate 2026HL-01765.

## 1. Reference Strain: E. coli K-12 MG1655

- AMRFinderPlus detected no matching AMR determinants under the selected database and settings.
- The output contained the column headers but no result records.

A no-hit result does not prove complete antibiotic susceptibility.

## 2. Clinical Isolate: 2026HL-01765

AMRFinderPlus detected 21 result records, including acquired resistance genes and resistance-associated point mutations.

### Detected resistance-associated genes

| Gene | Associated category |
|---|---|
| blaCMY-2 | Beta-lactam |
| blaNDM-5 | Beta-lactam / carbapenem |
| blaTEM-1 | Beta-lactam |
| blaOXA-1 | Beta-lactam |
| aac(3)-IId | Aminoglycoside |
| tet(B) | Tetracycline |
| aadA2 | Aminoglycoside |
| aadA5 | Aminoglycoside |
| dfrA12 | Trimethoprim |
| dfrA17 | Trimethoprim |
| aac(6')-Ib-cr5 | Aminoglycoside / quinolone-associated |
| sul1 | Sulfonamide |
| ble | Bleomycin-associated |

### Detected point mutations / markers

- ftsI_N337NYRIN
- cirA_W414Ter
- ompC_R195L
- gyrA_D87N
- gyrA_S83L
- parE_S458A
- parC_S80I

### Other detected determinant

- qacEdelta1 — associated with quaternary ammonium compound resistance/tolerance; classified as a stress-related determinant, not an antibiotic resistance gene.

## 3. Comparative Observation

The reference strain showed no detected AMRFinderPlus hits under the selected settings, whereas the clinical isolate showed multiple acquired resistance-associated genes and point mutations.

The results indicate differences in the predicted AMR genotypes of the two strains.

## 4. Output Files

### Clinical isolate
- `clinical_2026HL01765_amrfinderplus.tabular`
- `clinical_2026HL01765_identified_sequences.fasta`

The reference strain AMRFinderPlus tabular output is also included in this folder.

## 5. Important Limitations

- AMRFinderPlus identifies known resistance-associated genes and markers based on its database.
- Genotypic predictions do not independently confirm phenotypic antibiotic resistance.
- Antibiotic susceptibility testing (AST) is required to establish the isolate's actual susceptibility profile.
- No-hit results do not prove that an organism is fully susceptible.

## 6. Tool and Database

- Tool: AMRFinderPlus 4.2.7
- Platform: Galaxy
- Database version used: V4.2-2026-05-15.1

