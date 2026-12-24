# FastQC Quality Control Results

## 1. Objective

FastQC was used to assess the quality of paired-end whole-genome sequencing reads obtained for clinical *E. coli* isolate 2026HL-01765.

## 2. Sequencing Data

- Isolate: 2026HL-01765
- SRA Run: SRR42545604
- Sequencing platform: Illumina NextSeq 1000
- Sequencing type: Paired-end

## 3. FastQC Results

| Parameter | Forward Reads | Reverse Reads |
|---|---:|---:|
| Total sequences | 1,435,430 | 1,435,430 |
| Total bases | 214.3 Mbp | 214.1 Mbp |
| Sequence length | 100–151 bp | 100–151 bp |
| GC content | 50% | 50% |
| Poor-quality sequences | 0 | 0 |

## 4. Quality Assessment

### Forward reads
- Per-base sequence quality: PASS
- Per-tile sequence quality: PASS
- Poor-quality sequences: 0

### Reverse reads
- Per-base sequence quality: PASS
- Per-tile sequence quality: WARN
- Per-base sequence content: FAIL
- GC content: WARN
- Sequence length distribution: WARN
- Sequence duplication levels: WARN
- Adapter content: PASS
- Overrepresented sequences: PASS
- N content: PASS

## 5. Interpretation

The forward reads showed good overall quality.

The reverse reads showed some warnings and a failure in per-base sequence content. These observations should be considered during interpretation of downstream results.

The FastQC report was used as a quality assessment step before genome assembly.

## 6. Tool

FastQC — Galaxy platform

