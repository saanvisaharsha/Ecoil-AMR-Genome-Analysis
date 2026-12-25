# Comparative Analysis of Antimicrobial Resistance Genes in *Escherichia coli* Genome Assemblies

## Project Overview

This project focuses on the comparative analysis of antimicrobial resistance (AMR)-associated genes in seven publicly available *Escherichia coli* genome assemblies obtained from NCBI BioProject **PRJNA728709**.

The study combines genome assembly quality assessment and AMR gene identification using bioinformatics tools to investigate differences in the genomic profiles of the selected isolates.

## Dataset Selection Criteria

Seven *Escherichia coli* genome assemblies were selected from NCBI BioProject **PRJNA728709** for comparative analysis.

The following criteria were used:

1. All selected samples belong to the species *Escherichia coli*.
2. All seven samples are associated with the same BioProject (PRJNA728709).
3. All selected isolates have the serotype O26:H11.
4. All selected genome assemblies are classified as complete genomes.
5. Host and sample-source metadata were recorded where available.
6. Missing metadata was documented as "Not reported" rather than assumed.

### Data Quality Note

A discrepancy was identified between the sample-name and strain attributes in the BioSample records for EC07 and EC08. The assembly table was used to assign the sample IDs, and this discrepancy was considered during data interpretation.

## Genome Assembly Accession Details

The seven genome assemblies were retrieved from the NCBI Assembly Database.

| Isolate | Assembly Accession |
|---|---|
| EC02 | GCF_048571525.1 |
| EC03 | GCF_048569075.1 |
| EC04 | GCF_048569065.1 |
| EC05 | GCF_048569055.1 |
| EC06 | GCF_048569045.1 |
| EC07 | GCF_048569035.1 |
| EC08 | GCF_048569025.1 |

## Tools and Technologies

- **NCBI Assembly Database:** Source of the selected *E. coli* genome assemblies.
- **Galaxy Europe:** Platform used to perform the bioinformatics analysis.
- **QUAST:** Used to assess genome assembly quality through metrics such as genome length, GC content, contig count and N50.
- **AMRFinderPlus:** Used to identify known antimicrobial resistance-associated genes in the selected genome assemblies.
- **FASTA (.fna):** Format of the downloaded genome sequence files.

## Methodology

The analysis was carried out using the following workflow:

1. **Genome Selection:** Seven *E. coli* genome assemblies associated with BioProject PRJNA728709 were selected from NCBI.
2. **Sequence Retrieval:** Genome assemblies were downloaded in FASTA (.fna) format.
3. **Assembly Quality Assessment:** QUAST was used to evaluate genome assembly statistics, including total genome length, GC content, number of contigs and N50.
4. **AMR Gene Identification:** AMRFinderPlus was used to screen each genome assembly for known antimicrobial resistance-associated genes.
5. **Comparative Analysis:** The results from all seven isolates were compared to identify differences in their detected AMR-associated gene profiles.

### AMRFinderPlus Analysis Settings

- Organism: *Escherichia*
- Minimum coverage: 0.5
- Translation table: 11
- AMRFinderPlus version: 4.2.7
- Database version: 2026-05-15.1

## QUAST Results

QUAST was used to evaluate the quality and structural characteristics of the seven genome assemblies.

| Isolate | Contigs | Total Length (bp) | Largest Contig (bp) | GC (%) | N50 |
|---|---:|---:|---:|---:|---:|
| EC02 | 4 | 5,890,207 | 5,782,067 | 50.62 | 5,782,067 |
| EC03 | 4 | 5,665,221 | 5,440,762 | 50.62 | 5,440,762 |
| EC04 | 5 | 5,745,242 | 5,516,501 | 50.63 | 5,516,501 |
| EC05 | 4 | 5,771,560 | 5,662,153 | 50.61 | 5,662,153 |
| EC06 | 2 | 5,521,757 | 5,369,476 | 50.62 | 5,369,476 |
| EC07 | 5 | 5,944,073 | 5,473,360 | 50.49 | 5,473,360 |
| EC08 | 4 | 5,711,357 | 5,462,209 | 50.56 | 5,462,209 |

### QUAST Observations

- Genome assembly lengths ranged from approximately 5.52 Mb to 5.94 Mb.
- GC content ranged from 50.49% to 50.63%.
- The number of contigs ranged from 2 to 5.
- All seven assemblies had an N50 equal to their largest contig.
- All assemblies had L50 and L90 values of 1.
- No ambiguous bases (Ns) were reported in the assemblies.

## AMRFinderPlus Results

AMRFinderPlus was used to identify known AMR-associated genes across the seven genome assemblies.

The comparative analysis identified the **tet(B)** gene in isolate **EC07**.

### Detected AMR Gene

| Parameter | Result |
|---|---|
| Isolate | EC07 |
| Gene | tet(B) |
| Protein | Tet(B) tetracycline efflux MFS transporter |
| Antibiotic Class | Tetracycline |
| Sequence Identity | 100% |
| Reference Coverage | 100% |
| Alignment Length | 401 bp |
| Detection Method | EXACTX |

The *tet(B)* gene encodes a tetracycline efflux transporter associated with tetracycline resistance.

### Comparative AMR Gene Profile

| Isolate | AMRFinderPlus Result |
|---|---|
| EC02 | No hits detected |
| EC03 | No hits detected |
| EC04 | No hits detected |
| EC05 | No hits detected |
| EC06 | No hits detected |
| EC07 | *tet(B)* detected |
| EC08 | No hits detected |

No qualifying AMR-associated gene hits were detected in the other six isolates under the selected analysis settings.

## Discussion

The QUAST results showed that the seven genome assemblies had relatively similar GC content and a low number of contigs.

The AMRFinderPlus analysis identified *tet(B)* in EC07, while no qualifying AMR-associated gene hits were detected in the remaining six isolates.

This finding highlights differences in the detected AMR-associated gene profiles among the selected genome assemblies.

However, genomic screening alone cannot establish the actual antibiotic susceptibility or resistance phenotype of an isolate.

## Conclusion

This project demonstrates the application of bioinformatics tools in comparative genomic analysis and antimicrobial resistance gene screening.

QUAST provided information about genome assembly quality, while AMRFinderPlus enabled the identification of known AMR-associated genes.

The detection of *tet(B)* in EC07 highlights a difference in the AMR-associated gene profiles of the seven analysed *E. coli* genome assemblies.

## Limitations

- The analysis was based on publicly available genomic data and computational screening.
- No laboratory antimicrobial susceptibility testing was performed.
- Failure to detect a known AMR-associated gene does not establish that an isolate is antibiotic-susceptible.
- AMRFinderPlus identifies known reference-associated genes and may not detect novel or uncharacterised resistance mechanisms.
- The BioSample metadata discrepancy involving EC07 and EC08 should be considered when interpreting the results.

## References

1. NCBI Assembly Database: https://www.ncbi.nlm.nih.gov/assembly/
2. Gurevich et al. (2013). QUAST: Quality assessment tool for genome assemblies. *Bioinformatics*, 29(8), 1072–1075. https://doi.org/10.1093/bioinformatics/btt086
3. NCBI AMRFinderPlus: https://www.ncbi.nlm.nih.gov/pathogens/antimicrobial-resistance/AMRFinder/
4. Feldgarden et al. (2021). AMRFinderPlus and the Reference Gene Catalog facilitate examination of the genomic links among antimicrobial resistance, stress response, and virulence. *Scientific Reports*, 11, 12728. https://doi.org/10.1038/s41598-021-91456-0
5. Galaxy Training Network: https://training.galaxyproject.org/

---

**Project Area:** Bioinformatics | Comparative Genomics | Antimicrobial Resistance
