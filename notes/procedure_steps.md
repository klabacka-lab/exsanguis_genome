# A. exsanguis genome assembly – pipeline

Species: *Aspidoscelis exsanguis* (triploid, parthenogenetic, female)
Data: PacBio Revio HiFi reads from 2 sequencing runs

## Raw data
- Run 1: `/grphome/grp_reptile_genomics/exsanguis_genome/daniel_lizard/m84100_241113_062539_s3.hifi_reads.bc1017.fastq.gz` (FASTQ)
- Run 2: `/grphome/grp_reptile_genomics/exsanguis_genome/7889/m84100_250911_183557_s3.hifi_reads.bc1015.bam` (BAM)

## Software
- Conda environment `assembly`: samtools, seqkit, hifiasm v0.25.0-r726, quast, compleasm v0.2.10
- MitoHiFi: container `containers/mitohifi_master.sif`, run with apptainer v1.4.5 (`module load spack` then `module load apptainer`)

## Folders
- `jobs/` – job scripts, run in number order
- `results/` – small result tables
- `notes/` – this file
- `assembly/` – final assembly FASTAs (not on GitHub)
- `containers/` – software containers (not on GitHub)
- `logs/` – job logs (not on GitHub)
- `~/nobackup/autodelete/exsanguis/` – large intermediate files (auto-deleted after 12 weeks)

---

## Step 1: Convert run 2 BAM to FASTQ ✅
Run 1 is already FASTQ; run 2 needs converting.
- Run: `sbatch jobs/01_bam2fastq.job`
- What it does: turns the BAM into a compressed FASTQ so hifiasm can use it
- Output: `~/nobackup/autodelete/exsanguis/raw_fastq/m84100_250911_183557_s3.hifi_reads.bc1015.fastq.gz`

**Command**
- `samtools fastq -@ 8 $IN`: read the BAM and write the reads as FASTQ (8 threads)
- `| gzip > ...fastq.gz`: compress straight into a `.fastq.gz` file
- The warning `Coordinate sorted file. Read pairs may be out of order` is harmless (HiFi reads are single, not paired)

## Step 2: Read stats ✅
- Run: `sbatch jobs/02_read_stats.job`
- What it does: checks both FASTQs are complete and gives read numbers for the paper
- Output: `results/read_stats.tsv`

**Command**
- `seqkit stats -a -T -j 8`: all stats (`-a`), table format (`-T`), 8 threads (`-j`)

**Results**
- Run 1: 6.96 M reads, 91.2 Gb, read N50 13.0 kb
- Run 2: 7.37 M reads, 59.6 Gb, read N50 9.4 kb
- Total: 14.3 M reads, 150.8 Gb

## Step 3: Genome assembly (hifiasm) ✅
- Run: `sbatch jobs/03_hifiasm.job`
- What it does: assembles the genome from both runs as a triploid (3 copies)
- Output (in `assembly/`):
  - `aexs.asm.bp.p_utg.fasta` – all copies kept → used for all next steps
  - `aexs.asm.bp.p_ctg.fasta` – collapsed version, for reference
- Resources used: 5.1 h, 151 GB peak memory (48 cores, 500 GB requested)

**hifiasm command**
- `-o aexs.asm`: prefix for every output file
- `-t 48`: 48 threads (matches `--ntasks`)
- `--n-hap 3`: the genome has 3 copies (triploid); default is 2
- `$RUN1 $RUN2`: the two read files, assembled together

**awk lines (GFA → FASTA)**
- hifiasm saves results as `.gfa`, a graph format; `S` lines hold the sequences (name + DNA), other lines describe connections
- `/^S/`: only use lines starting with `S`
- `print ">"$2"\n"$3`: print `>` + name, then the DNA on the next line
- The DNA is not changed; it is only converted to FASTA, which the next tools need

## Step 4: Assembly QC – contiguity (QUAST) ✅
- Run: `sbatch jobs/04_quast.job`
- What it does: measures number of contigs, their lengths (N50), total size and GC%
- Output: `results/quast_report.tsv`
- Setup note: QUAST needs `distutils`, removed in Python 3.12+. Fix: `conda install -c conda-forge setuptools`

**QUAST command**
- `quast.py file1 file2`: measures both assemblies side by side
- `-o`: output folder, `-t 16`: 16 threads
- `--large`: settings for big genomes, `--eukaryote`: eukaryotic organism
- `--labels p_utg,p_ctg`: column names in the report

**Results**

| | p_utg | p_ctg |
|---|---|---|
| Contigs | 14,129 | 539 |
| N50 | 2.26 Mb | 51.7 Mb |
| L50 | 711 | 15 |
| Largest contig | 10.6 Mb | 159 Mb |
| Total size | 5.20 Gb | 2.62 Gb |
| GC | 43.0% | 43.2% |
| N's per 100 kb | 0 | 0 |

- p_utg is more fragmented because it breaks wherever the 3 copies differ
- p_utg is ~2x the size of p_ctg (not 3x): some regions where copies are very similar are probably merged
- GC matches the reads (~42–43%), no gaps

## Step 5: Assembly QC – gene completeness (compleasm) ✅
- Run: `sbatch jobs/05_compleasm.job`
- What it does: checks what % of genes found in almost all reptiles and birds are present in the assembly, and whether they appear once (single) or more (duplicated)
- Database: `sauropsida_odb12` (OrthoDB v12, 6,118 genes from 79 reptile/bird genomes), downloaded on the login node first (compute nodes have no internet): `compleasm download sauropsida --odb odb12 -L ~/nobackup/autodelete/exsanguis/compleasm/mb_downloads`
- Output: `results/compleasm_p_utg.txt`, `results/compleasm_p_ctg.txt`
- Time: 2 h for both

**compleasm command**
- `for A in p_utg p_ctg`: run once for each assembly
- `-a`: assembly file, `-o`: output folder
- `-l sauropsida --odb odb12`: gene set and version
- `-L`: folder with the downloaded database
- `-t 30`: 30 threads

**How to read the results**
- Single (S): found complete, once; Duplicated (D): found complete, 2+ times
- Fragmented (F): only part found; Missing (M): not found
- Complete (C) = S + D

**Results**

| | p_utg | p_ctg |
|---|---|---|
| Complete | 97.2% | 97.1% |
| Single | 2.0% | 45.8% |
| Duplicated | 95.2% | 51.3% |
| Fragmented | 0.3% | 0.3% |
| Missing | 2.5% | 2.6% |

- 97% complete: almost all expected genes are present and whole
- p_utg 95% duplicated: the separate parental copies are kept, which is needed to split by parent later
- p_ctg did not fully collapse to one copy (about half the genes still duplicated), another reason to use p_utg

## Step 6: Mitochondrial genome (MitoHiFi) ⏳
- Run: `sbatch jobs/06_mitohifi.job`
- What it does: finds the mitochondrial contigs in p_utg, builds one circular mitogenome, annotates its genes, and lists which contigs are mitochondrial (to remove from the nuclear assembly next)
- Reference: NC_067817.1 (*Aspidoscelis exsanguis* mitogenome, same species), downloaded on the login node into `~/nobackup/autodelete/exsanguis/mitohifi/reference/` with: `apptainer exec --no-home --bind $PWD:$PWD ~/exsanguis_genome/containers/mitohifi_master.sif findMitoReference.py --species "Aspidoscelis exsanguis" --email alosuna@byu.edu --outfolder . --min_length 14000`
- Output: `results/mitohifi/` (final_mitogenome.fasta, final_mitogenome.gb, contigs_stats.tsv)

**MitoHiFi command**
- `apptainer exec <container> mitohifi.py`: run MitoHiFi from inside the container
- `--no-home`: don't load home settings (like conda) inside the container
- `--bind A:A`: let the container see the assembly and work folders
- `-c`: use contigs from an assembly (p_utg)
- `-f` / `-g`: reference mitogenome sequence (.fasta) and annotation (.gb)
- `-o 2`: vertebrate mitochondrial genetic code
- `-t 12`: 12 threads
