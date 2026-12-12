# A. exsanguis genome assembly – pipeline

Species: *Aspidoscelis exsanguis* (triploid, parthenogenetic, female)
Data: PacBio Revio HiFi reads from 2 sequencing runs

**Final assembly (Part 1): `assembly/aexs.p_utg.nomito.fasta`**
14,107 contigs, 5.19 Gb, N50 2.26 Mb, 97.2% gene completeness (sauropsida_odb12)

## Raw data
- Run 1: `/grphome/grp_reptile_genomics/exsanguis_genome/daniel_lizard/m84100_241113_062539_s3.hifi_reads.bc1017.fastq.gz` (FASTQ)
- Run 2: `/grphome/grp_reptile_genomics/exsanguis_genome/7889/m84100_250911_183557_s3.hifi_reads.bc1015.bam` (BAM)

## Software
- Conda environment `assembly`: samtools, seqkit, hifiasm v0.25.0-r726, quast, compleasm v0.2.10, kmc, genomescope2, minimap2 v2.31, blast
- Conda environment `blobtools`: blobtools v1.1.1, python 3.9, samtools (separate env because BlobTools v1 needs an older Python; installing it in `assembly` could break the other tools)
- MitoHiFi: container `containers/mitohifi_master.sif`, run with apptainer v1.4.5 (`module load spack` then `module load apptainer`)
- BLAST database: NCBI `nt` + taxonomy files (`taxdb`) at `/apps/blast/databases/`
- NCBI taxonomy (`nodes.dmp`, `names.dmp`) for BlobTools: downloaded from `https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/taxdump.tar.gz`

## Folders
- `jobs/` – job scripts, run in number order
- `results/` – small result tables and plots
- `notes/` – this file
- `assembly/` – assembly FASTAs (not on GitHub)
- `containers/` – software containers (not on GitHub)
- `logs/` – job logs (not on GitHub)
- `~/nobackup/autodelete/exsanguis/` – large intermediate files (auto-deleted after 12 weeks)

## File trail
`aexs.asm.bp.p_utg.fasta` (Step 3) → `aexs.p_utg.nomito.fasta` (Step 7, mito removed) → final assembly (Step 8 removed nothing)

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

## Step 2b (optional): Genome size and ploidy (KMC + GenomeScope) ✅
Optional: the assembly does not need it, but it gives the genome size (one copy), how different the 3 copies are (heterozygosity), and a plot supporting triploidy. Useful for the paper and to judge assembly size.
- Run: `sbatch jobs/02b_kmc_genomescope.job`
- What it does: KMC counts every 21-letter DNA word (k-mer) in the reads; GenomeScope fits a model to how often each word appears
- Input list: `~/nobackup/autodelete/exsanguis/kmc/files.txt` (full paths to both FASTQs, one per line)
- Output: `results/genomescope/` (summary.txt, plots, reads.histo)
- Time: 27 min

**Commands**
- `kmc -k21`: count 21-letter words
- `-t24 -m300`: 24 threads, up to 300 GB memory
- `-ci1 -cs10000`: keep words seen at least once, count up to 10,000 copies
- `@files.txt`: read the files listed in `files.txt`
- `kmc_tools transform ... histogram`: make the frequency table GenomeScope needs
- `genomescope2 -k 21 -p 3`: fit the model with k-mer length 21 and ploidy 3 (triploid)

**Results**
- Haploid genome size (one copy): ~1.45 Gb → full triploid genome ~4.34 Gb
- Heterozygosity: 4.3% (aab 3.6%, abc 0.73%) – very high, consistent with hybrid origin
- k-mer coverage per copy: 30.9x; read error rate 0.14%; model fit 82–97%
- Plot shows peaks at ~31x, ~62x and ~93x (1:2:3), the expected pattern for a triploid
- Most variable sites are aab (2 copies match, 1 differs), suggesting two parental copies are more similar to each other than to the third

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
- Compared with the GenomeScope estimate (~4.34 Gb for 3 copies), p_utg (5.20 Gb) is ~1.2x larger: all 3 copies seem present plus some redundancy (GenomeScope also tends to underestimate repeat-rich genomes)
- p_ctg (2.62 Gb) is ~1.8x one copy, so it did not collapse to a single copy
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

## Step 6: Mitochondrial genome (MitoHiFi) ✅
- Run: `sbatch jobs/06_mitohifi.job`
- What it does: finds the mitochondrial contigs in p_utg, builds one circular mitogenome, annotates its genes, and lists which contigs are mitochondrial
- Reference: NC_067817.1 (*Aspidoscelis exsanguis* mitogenome, same species, 16,288 bp, 37 genes), downloaded on the login node into `~/nobackup/autodelete/exsanguis/mitohifi/reference/` with: `apptainer exec --no-home --bind $PWD:$PWD ~/exsanguis_genome/containers/mitohifi_master.sif findMitoReference.py --species "Aspidoscelis exsanguis" --email alosuna@byu.edu --outfolder . --min_length 14000`
- Output: `results/mitohifi/` (final_mitogenome.fasta, final_mitogenome.gb, final_mitogenome.annotation.png, contigs_stats.tsv)
- Time: 27 min

**MitoHiFi command**
- `apptainer exec <container> mitohifi.py`: run MitoHiFi from inside the container
- `--no-home`: don't load home settings (like conda) inside the container
- `--bind A:A`: let the container see the assembly and work folders
- `-c`: use contigs from an assembly (p_utg)
- `-f` / `-g`: reference mitogenome sequence (.fasta) and annotation (.gb)
- `-o 2`: vertebrate mitochondrial genetic code
- `-t 12`: 12 threads

**Results**
- Final mitogenome: 17,400 bp, 37 genes (13 protein-coding, 22 tRNA, 2 rRNA), circular, no frameshifts, built from contig `utg000008l`
- About 1.1 kb longer than the reference, likely due to length variation in the repetitive control region
- 22 contigs in p_utg identified as mitochondrial (listed in `contigs_filtering/contigs_ids.txt`)

## Step 7: Remove mitochondrial contigs ✅
- What it does: removes the 22 mitochondrial contigs from the nuclear assembly
- Checked first: all 22 contigs are 17–39 kb (1 to ~2 mitogenome lengths; hifiasm writes circular genomes as linear pieces that wrap around), so none are large nuclear contigs
- Commands (login node, quick):
  - `cp ~/nobackup/autodelete/exsanguis/mitohifi/contigs_filtering/contigs_ids.txt results/mitohifi/mito_contig_ids.txt`
  - `seqkit grep -v -f results/mitohifi/mito_contig_ids.txt assembly/aexs.asm.bp.p_utg.fasta > assembly/aexs.p_utg.nomito.fasta`
- `seqkit grep -v -f list`: keep every contig NOT in the list
- Output: `assembly/aexs.p_utg.nomito.fasta` (original p_utg kept unchanged)

**Results**
- Contigs: 14,129 → 14,107 (22 removed)
- Size: 5,195,437,148 → 5,194,878,744 bp (558,404 bp removed)

## Step 8: Contamination check (BlobTools) ✅
- What it does: looks for contigs from other organisms (bacteria, parasites, lab contamination) using 3 things per contig: what it matches in NCBI (BLAST), read coverage, and GC%. Real lizard contigs cluster together; contaminants stand apart.
- Input: `assembly/aexs.p_utg.nomito.fasta`
- Work folder: `~/nobackup/autodelete/exsanguis/blobtools/`

**8a. Map reads (coverage)**
- Run: `sbatch jobs/08a_blobtools_map.job`
- `minimap2 -ax map-hifi -t 32`: align both HiFi read files to the assembly
- `samtools sort -@ 8 -m 4G`: sort alignments by position
- `samtools index -c`: index the BAM (`-c` for large contigs)
- Output: `nomito_sorted.bam` (39 GB)
- Results: 1.1 h, 34 GB memory; all 14,326,436 reads included, 99.99% mapped (`samtools flagstat`)

**8b. BLAST against NCBI nt (taxonomy)**
- Setup (login node): split the assembly into 100 files of whole contigs so BLAST runs in parallel (same results, just faster):
  - `seqkit split2 -p 100 -O chunks assembly/aexs.p_utg.nomito.fasta`
  - `ls chunks/*.fasta > chunk_list.txt`
- Run: `sbatch jobs/08b_blobtools_blast.job` (job array, 100 jobs)
- `--array=1-100`: one job per chunk; each picks its line from `chunk_list.txt`
- `export BLASTDB=/apps/blast/databases`: location of `nt` and taxonomy files
- `blastn -task megablast`: fast search for long, similar sequences
- `-outfmt "6 qseqid staxids bitscore std"`: table format BlobTools needs
- `-max_target_seqs 10 -max_hsps 1 -evalue 1e-25`: keep only strong top hits
- Combine after all finish: `cat blast_out/chunk_*.out > nomito.blast.out`
- Results: all 100 completed (slowest ~24 h); 133,200 hits; 13,578 of 14,107 contigs (96%) have at least one hit, 529 no-hit

**8c. Build the BlobTools database, plots and table**
- Setup (login node): download NCBI taxonomy into `taxdump/`: `wget https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/taxdump.tar.gz` then `tar -xzf taxdump.tar.gz nodes.dmp names.dmp`
- Run: `sbatch jobs/08c_blobtools_create.job` (17 min)
- `samtools index`: `.bai` index (BlobTools v1 expects this type)
- `blobtools create -i -b -t --nodes --names`: combine assembly, coverage, BLAST hits and taxonomy into one database
- `blobtools plot -r phylum`: blob plot colored by phylum
- `blobtools view -r phylum`: table with one row per contig (length, GC, coverage, taxonomy)
- Output: `results/blobtools/` (plots, stats.txt summary, table)
- Note: the superkingdom level gives "undef" for all contigs because NCBI renamed "superkingdom" to "domain" in 2025 and BlobTools v1 still looks for the old name. Phylum works and is used.

**Results (phylum)**

| Group | Contigs | DNA | % | GC | Coverage |
|---|---|---|---|---|---|
| Chordata | 12,384 | 4.85 Gb | 93.4% | 44% | 16.3 |
| Arthropoda | 1,178 | 315 Mb | 6.1% | 43% | 12.8 |
| no-hit | 529 | 21.4 Mb | 0.4% | 47% | 8.2 |
| Mollusca | 14 | 5.9 Mb | 0.1% | 49% | 14.0 |
| Cnidaria | 1 | 19 kb | ~0% | 42% | 2.9 |
| unresolved | 1 | 51 kb | ~0% | 49% | 34.2 |

- No bacteria detected
- Arthropoda contigs are lizard DNA, not contamination: same GC and coverage as Chordata; best hits are short (mean 482 bp on contigs often Mb long); many have a whiptail lizard (*A. hyperythrus*, *A. inornatus*) as their single best hit; 0 contigs have a long (>5 kb), near-identical (>95%) hit to an arthropod. The label comes from BlobTools summing scores of many short hits (likely shared transposable elements) to recently sequenced insect genomes.
- Mollusca/Cnidaria/unresolved contigs: best hits are to a mix of distant animals (molluscs, birds, a bat, a ray, a gecko) all at ~80–87% identity, the pattern of highly conserved sequence shared across animals (e.g. ribosomal DNA), not contamination. The Cnidaria hit is only 416 bp.
- **0 contigs removed.** `aexs.p_utg.nomito.fasta` is the final assembly.

**Check commands (login node)**
- List contigs by phylum: `awk '$9=="Arthropoda"{print $1}' aexs_nomito.blobDB.table.txt > arthropoda_contigs.txt`
- Best hit per contig: `awk 'NR==FNR{a[$1];next} ($1 in a)' arthropoda_contigs.txt nomito.blast.out | sort -k1,1 -k3,3gr | awk '!seen[$1]++' > arthropoda_besthit.tsv`
- Mean identity and length of best hits: `awk '{p+=$6; l+=$7} END{print p/NR, l/NR}' arthropoda_besthit.tsv`

## Step 9: Final assembly QC ✅
- Run: `sbatch jobs/09_final_qc.job`
- What it does: runs QUAST and compleasm (same settings as Steps 4–5) on the final assembly, for the "after refinement" numbers in the paper
- Output: `results/final_quast_report.tsv`, `results/final_compleasm.txt`

**Results – final assembly (`aexs.p_utg.nomito.fasta`)**

| | Final |
|---|---|
| Contigs | 14,107 |
| Total size | 5,194,878,744 bp |
| N50 | 2.26 Mb |
| L50 | 711 |
| N90 | 372 kb |
| Largest contig | 10.6 Mb |
| GC | 43.0% |
| N's per 100 kb | 0 |
| Complete (compleasm) | 97.2% |
| Single | 2.0% |
| Duplicated | 95.2% |
| Fragmented | 0.3% |
| Missing | 2.5% |

- Same as the raw p_utg except for the 22 removed mito contigs: cleanup removed nothing important

---

## Part 1 complete: genome assembled ✅
Next (Part 2): assign contigs to the 3 parental species (*A. burti*, *A. arizonae*, *A. scalaris*) with RAD-seq data, split into 3 subgenomes, QC each.
