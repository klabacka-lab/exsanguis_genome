# Aspidoscelis exsanguis genome assembly

Genome assembly of the triploid, parthenogenetic whiptail lizard *Aspidoscelis exsanguis* (KLab, BYU).
Goal: assemble the full genome from PacBio HiFi reads, then split it into the 3 parental
subgenomes (*A. burti*, *A. arizonae*, *A. scalaris*) and annotate each.

## Where things are (BYU supercomputer)
- Raw HiFi reads run 1: `/grphome/grp_reptile_genomics/exsanguis_genome/daniel_lizard/m84100_241113_062539_s3.hifi_reads.bc1017.fastq.gz`
- Raw HiFi reads run 2: `/grphome/grp_reptile_genomics/exsanguis_genome/7889/m84100_250911_183557_s3.hifi_reads.bc1015.bam`
- This project: `~alosuna/exsanguis_genome/`
- Final assembly: `~alosuna/exsanguis_genome/assembly/aexs.p_utg.nomito.fasta`

## Folders
- `jobs/` – job scripts, run in number order with `sbatch jobs/XX_name.job`
- `notes/procedure_steps.md` – step-by-step pipeline with commands, explanations and results
- `results/` – small result tables and plots
- `assembly/`, `containers/`, `logs/` – big files and logs, kept on the cluster only (not on GitHub)

## Software
- Conda env `assembly`: samtools, seqkit, hifiasm v0.25.0, quast, compleasm v0.2.10, kmc, genomescope2, minimap2, blast
- Conda env `blobtools`: blobtools v1.1.1 (python 3.9)
- MitoHiFi container, run with apptainer

## Steps
### Part 1: Genome assembly ✅
1. Convert run 2 BAM to FASTQ – `01_bam2fastq.job` ✅
2. Read stats – `02_read_stats.job` ✅
2b. (optional) Genome size and ploidy, KMC + GenomeScope – `02b_kmc_genomescope.job` ✅
3. Genome assembly, hifiasm – `03_hifiasm.job` ✅
4. Assembly QC, QUAST – `04_quast.job` ✅
5. Assembly QC, compleasm – `05_compleasm.job` ✅
6. Mitochondrial genome, MitoHiFi – `06_mitohifi.job` ✅
7. Remove mitochondrial contigs (login node commands) ✅
8. Contamination check, BlobTools – `08a_blobtools_map.job`, `08b_blobtools_blast.job`, `08c_blobtools_create.job` ✅
9. Final assembly QC – `09_final_qc.job` ✅

### Part 2: Split by parent
10. RAD-seq mapping and parent assignment
11. Split into 3 subgenomes
12. QC each subgenome

### Part 3: Annotation (per subgenome)
13. Repeats (Earl Grey)
14. Genes (GALBA)
15. Function (compleasm protein mode, BLAST, Blast2GO)

Details for each step: `notes/procedure_steps.md`
