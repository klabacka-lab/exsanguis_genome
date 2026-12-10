# A. exsanguis assembly – procedure log

## Raw data
- Run 1: `/grphome/grp_reptile_genomics/exsanguis_genome/daniel_lizard/m84100_241113_062539_s3.hifi_reads.bc1017.fastq.gz` (FASTQ)
- Run 2: `/grphome/grp_reptile_genomics/exsanguis_genome/7889/m84100_250911_183557_s3.hifi_reads.bc1015.bam` (BAM, needs converting)

## Software
- Conda environment `assembly`: samtools, seqkit, hifiasm v0.25.0-r726, quast

## Step 1: Convert run 2 BAM to FASTQ ✅
(Run 1 is already in FASTQ format.)
- Run: `sbatch jobs/01_bam2fastq.job`
- What it does: turns the BAM into a compressed FASTQ so hifiasm can use it
- Output: `~/nobackup/autodelete/exsanguis/raw_fastq/m84100_250911_183557_s3.hifi_reads.bc1015.fastq.gz`

## Step 2: Read stats ✅
- Run: `sbatch jobs/02_read_stats.job`
- What it does: checks both FASTQs are complete and gives read numbers for the paper
- Output: `results/read_stats.tsv`
- Run 1: 6.96 M reads, 91.2 Gb, read N50 13.0 kb
- Run 2: 7.37 M reads, 59.6 Gb, read N50 9.4 kb (shorter reads)
- Total: 14.3 M reads, 150.8 Gb (~30x per genome copy, estimated)

## Step 3: Genome assembly (hifiasm) ✅
- Run: `sbatch jobs/03_hifiasm.job`
- What it does: assembles the genome from both runs as a triploid (3 copies)
- Output (moved to `~/exsanguis_genome/assembly/`, not on GitHub):
  - `aexs.asm.bp.p_utg.fasta` – all copies (4.9 GB) → used for splitting by parent later
  - `aexs.asm.bp.p_ctg.fasta` – one collapsed copy (2.5 GB) → for comparison
- Result: job 15320925, finished in 5.1 h, peak memory 151 GB
- Compared to Daniel's diploid run: p_utg similar (5.09 GB), p_ctg about half (was 4.87 GB) because hifiasm now collapses 3 copies instead of 2

**hifiasm command**
- `-o aexs.asm`: prefix (start of the name) for every output file
- `-t 48`: use 48 threads (matches `--ntasks`)
- `--n-hap 3`: the genome has 3 copies (triploid); default is 2
- `$RUN1 $RUN2`: the two read files to assemble together

**awk lines (GFA → FASTA)**
- hifiasm saves results as `.gfa`, a graph format with different line types:
  - `S` lines = the actual sequences (contig name + DNA)
  - other lines (`L`, `A`, ...) = how pieces connect and which reads built them
- `/^S/`: only look at lines that start with `S`
- `print ">"$2"\n"$3`: print `>` + the name (column 2), then the DNA (column 3) on the next line
- `> ....fasta`: save it as a FASTA file
- In short, the awk lines don't change the assembly. They pull the DNA out of the graph file and save it in the simpler format the next tools (QUAST, compleasm, MitoHiFi) can read.

## Step 4: Assembly QC – QUAST ✅
- Run: `sbatch jobs/04_quast.job`
- What it does: measures how many pieces (contigs) the assembly has, how long they are (N50), total size, and GC% for p_utg and p_ctg
- Output: `results/quast_report.tsv` (full report in `~/nobackup/autodelete/exsanguis/quast/`)

**QUAST command**
- `quast.py file1 file2`: measures both assemblies side by side
- `-o`: output folder
- `-t 16`: use 16 threads
- `--large`: settings for big genomes
- `--eukaryote`: the organism is a eukaryote
- `--labels p_utg,p_ctg`: names for the columns in the report
- `cp ... report.tsv`: copies the small summary table into the repo

**Fix needed:** first run (job 16239159) failed with `No module named 'distutils'` (QUAST needs a module removed in Python 3.12+). Fixed with `conda install -c conda-forge setuptools` in the `assembly` env.

**Results** (job 16239246, 8 min)

| | p_utg | p_ctg | Daniel p_utg | Daniel p_ctg |
|---|---|---|---|---|
| Contigs | 14,129 | 539 | 12,627 | 1,988 |
| N50 | 2.26 Mb | 51.7 Mb | 1.8 Mb | 6 Mb |
| L50 | 711 | 15 | | |
| Largest contig | 10.6 Mb | 159 Mb | | |
| Total size | 5.20 Gb | 2.62 Gb | ~5.1 Gb | ~4.9 Gb |
| GC | 43.0% | 43.2% | | |
| N's per 100 kb | 0 | 0 | | |

- p_ctg is much more contiguous than Daniel's (N50 6 → 52 Mb; half the genome in 15 contigs, near chromosome size)
- p_utg improved slightly; it breaks wherever the 3 copies differ (to improve later by reassembling each subgenome)
- p_utg is ~2x p_ctg, not 3x: some regions where copies are very similar are probably merged
- GC matches the reads (~42–43%), no gaps
