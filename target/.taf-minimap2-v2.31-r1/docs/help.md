taf-minimap2 2.31-r1

TAFFISH wrapper for minimap2, a fast nucleotide sequence aligner for long
reads, short reads, spliced RNA-seq reads, assembly alignment, and all-vs-all
overlap. This app packages upstream minimap2 2.31, runtime 2.31-r1302.

Usage:
  taf-minimap2 [TAFFISH-OPTION]
  taf-minimap2 [MINIMAP2-ARGS...]
  taf-minimap2 [COMMAND] [COMMAND-ARGS...]

Wrapper options:
  -h, --help       Show this help text
  -v, --version    Show the TAFFISH package version
  --compile        Print generated shell code instead of running it
  --               Stop parsing wrapper options

Default upstream command:
  minimap2

Command mode:
  taf-minimap2 -- --help
  taf-minimap2 minimap2 --help
  taf-minimap2 paftools.js
  taf-minimap2 paftools.js version

Common workflows:
  taf-minimap2 minimap2 -x map-ont reference.fa reads.fq > aln.paf
  taf-minimap2 minimap2 -a -x map-hifi reference.fa reads.fq > aln.sam
  taf-minimap2 minimap2 -a -x sr reference.fa read1.fq read2.fq > aln.sam
  taf-minimap2 minimap2 -a -x splice reference.fa cdna_reads.fa > splice.sam
  taf-minimap2 minimap2 -cx asm5 --cs reference.fa assembly.fa > asm.paf

Option-leading shorthand:
  taf-minimap2 -x map-ont reference.fa reads.fq > aln.paf

Index workflow:
  taf-minimap2 minimap2 -x map-ont -d reference.map-ont.mmi reference.fa
  taf-minimap2 minimap2 -a reference.map-ont.mmi reads.fq > aln.sam

PAF helper examples:
  taf-minimap2 paftools.js stat asm.paf > asm.stats.txt
  taf-minimap2 paftools.js view asm.paf > asm.view.txt
  taf-minimap2 paftools.js sim2bed simulated.txt > simulated.bed
  taf-minimap2 paftools.js badread2fa reference.fa.fai badread.fq > reads.fa

Common minimap2 presets:
  map-pb       PacBio CLR genomic reads
  map-ont      Oxford Nanopore genomic reads
  map-hifi     PacBio HiFi/CCS genomic reads
  lr:hq        high-quality long reads, including ONT Q20-style reads
  sr           short genomic reads
  splice       long-read spliced RNA/cDNA alignment
  splice:hq    high-quality long-read spliced alignment
  splice:sr    short-read RNA-seq spliced alignment
  asm5         assembly alignment for close sequences
  asm10        assembly alignment around 10 percent divergence
  asm20        assembly alignment around 20 percent divergence
  ava-pb       PacBio all-vs-all read overlap
  ava-ont      Oxford Nanopore all-vs-all read overlap

Packaged commands:
  minimap2      upstream aligner
  paftools.js   upstream PAF/SAM helper script
  k8            JavaScript shell used by paftools.js

Platform:
  image: ghcr.io/taffish/minimap2:2.31-r1
  backends: docker, podman, apptainer
  native platforms: linux/amd64, linux/arm64

Boundaries:
  - PAF is the default minimap2 output; use -a for SAM and -c for CIGAR in PAF.
  - Add --cs when downstream tools need minimap2's cs tag.
  - Minimap2 can read gzip-compressed FASTA/FASTQ input through zlib.
  - Saved .mmi indexes lock in indexing parameters such as -k, -w, -H, and -I.
  - The image includes minimap2, paftools.js, k8, upstream docs, and the man page.
  - The image does not include mappy, Python, Cython, samtools, bgzip/tabix,
    VCF normalizers, visualization tools, or reference databases.
  - BAM/CRAM conversion, sorting, indexing, advanced compression, and downstream
    variant processing should be handled by dedicated TAFFISH tools or flows.
  - Minimap2 2.31 fixes old alignment bugs and can occasionally produce
    alignments that differ from 2.30.
  - Input and output paths should be accessible from the current working
    directory or from mounted user paths.

Upstream:
  project: minimap2
  homepage/manual: https://lh3.github.io/minimap2/
  release:         https://github.com/lh3/minimap2/releases/tag/v2.31
