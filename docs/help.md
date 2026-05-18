taf-minimap2 2.30-r1

TAFFISH wrapper for minimap2, a fast pairwise nucleotide sequence aligner for
long reads, short reads, spliced RNA-seq reads, assembly alignment, and
all-vs-all overlap.

Usage:
  taf-minimap2 [TAF-APP-OPTION]
  taf-minimap2 [MINIMAP2-ARGS...]
  taf-minimap2 [COMMAND] [COMMAND-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Stop parsing TAFFISH wrapper options

Upstream help:
  taf-minimap2 -- --help
  taf-minimap2 minimap2 --help
  taf-minimap2 paftools.js
  taf-minimap2 paftools.js version

Recommended examples:
  taf-minimap2 minimap2 -x map-ont reference.fa reads.fq > aln.paf
  taf-minimap2 minimap2 -a -x map-hifi reference.fa reads.fq > aln.sam
  taf-minimap2 minimap2 -a -x sr reference.fa read1.fq read2.fq > aln.sam
  taf-minimap2 minimap2 -a -x splice reference.fa cdna_reads.fa > splice.sam
  taf-minimap2 minimap2 -cx asm5 --cs reference.fa assembly.fa > asm.paf
  taf-minimap2 minimap2 -x ava-ont reads.fq reads.fq > overlaps.paf

Option-leading shorthand:
  taf-minimap2 -x map-ont reference.fa reads.fq > aln.paf
  taf-minimap2 -a -x splice:hq reference.fa iso_seq_reads.fa > iso.sam

Index workflow:
  taf-minimap2 minimap2 -x map-ont -d reference.map-ont.mmi reference.fa
  taf-minimap2 minimap2 -a reference.map-ont.mmi reads.fq > aln.sam

PAF helper examples:
  taf-minimap2 paftools.js stat asm.paf > asm.stats.txt
  taf-minimap2 paftools.js view asm.paf > asm.view.txt
  taf-minimap2 paftools.js gff2bed annotation.gff3 > annotation.bed
  taf-minimap2 paftools.js splice2bed splice.sam > splice.bed
  taf-minimap2 k8 /usr/local/bin/paftools.js version

Common minimap2 presets:
  map-pb       PacBio CLR genomic reads
  map-ont      Oxford Nanopore genomic reads
  map-hifi     PacBio HiFi/CCS genomic reads
  lr:hq        high-quality long reads, including ONT Q20-style reads
  sr           short genomic reads
  splice       long-read spliced RNA/cDNA alignment
  splice:hq    high-quality long-read spliced alignment
  splice:sr    short-read RNA-seq spliced alignment
  asm5         assembly-to-assembly alignment for close sequences
  asm10        assembly-to-assembly alignment around 10 percent divergence
  asm20        assembly-to-assembly alignment around 20 percent divergence
  ava-pb       PacBio all-vs-all read overlap
  ava-ont      Oxford Nanopore all-vs-all read overlap

Notes:
  - This command runs minimap2 inside the TAFFISH container image.
  - `taf-minimap2 --help` shows TAFFISH app help; use `taf-minimap2 -- --help`
    or `taf-minimap2 minimap2 --help` for upstream minimap2 help.
  - Because this is a command-mode TAFFISH tool, the first non-option argument
    is the in-container command. For explicit command-mode usage, write
    `taf-minimap2 minimap2 ...` or `taf-minimap2 paftools.js ...`.
  - PAF is the default minimap2 output. Use `-a` for SAM and `-c` for CIGAR in
    PAF. Add `--cs` when downstream tools need minimap2's cs tag.
  - Minimap2 can read gzip-compressed FASTA/FASTQ input through zlib.
  - Saved `.mmi` indexes lock in indexing parameters such as `-k`, `-w`, `-H`,
    and `-I`; build separate indexes for different data types when needed.
  - The image includes `paftools.js` and `k8`, matching the official minimap2
    binary bundle's PAF-helper workflow.
  - This focused image does not include the Python binding `mappy`, Python,
    Cython, samtools, bgzip/tabix, VCF normalizers, visualization tools, or
    reference databases.
  - BAM/CRAM conversion, sorting, indexing, compression beyond ordinary gzip,
    and downstream variant processing should be handled by dedicated TAFFISH
    tools or flows.
  - Input and output paths should be accessible from the current working
    directory or from mounted user paths.
  - This image packages upstream minimap2 2.30 from source in a Debian 12
    runtime image.

Container:
  image: ghcr.io/taffish/minimap2:2.30-r1
  supported backends: apptainer, podman, docker
  supported platforms: linux/amd64, linux/arm64

Upstream:
  project: minimap2
  homepage/manual: https://lh3.github.io/minimap2/
  source:          https://github.com/lh3/minimap2
  release:         https://github.com/lh3/minimap2/releases/tag/v2.30
  license:         MIT
  citation:        Li 2018, doi:10.1093/bioinformatics/bty191, PMID:29750242
                   Li 2021, doi:10.1093/bioinformatics/btab705, PMID:34623391
