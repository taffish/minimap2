# taf-minimap2

TAFFISH wrapper for [minimap2](https://github.com/lh3/minimap2), a fast and
versatile nucleotide sequence aligner for long reads, short reads, spliced
RNA-seq reads, assembly-to-assembly alignment, and all-vs-all read overlap.

This repository packages upstream minimap2 2.30 as a TAFFISH tool app. It
builds the official `v2.30` source release in a Debian 12 container image,
installs the upstream `minimap2` executable, and includes `paftools.js` with
the `k8` JavaScript shell used by the official minimap2 binary bundle.

## Installation

Install from the public TAFFISH Hub index:

```sh
taf update
taf install minimap2
```

Install the exact release:

```sh
taf install minimap2 2.30-r1
```

For local testing before the app is published to the public index:

```sh
taf install --from .
```

## Usage

Show TAFFISH app help:

```sh
taf-minimap2 --help
```

Show upstream minimap2 help:

```sh
taf-minimap2 -- --help
taf-minimap2 minimap2 --help
```

Run minimap2 through command mode:

```sh
taf-minimap2 minimap2 -x map-ont reference.fa reads.fq > aln.paf
taf-minimap2 minimap2 -a -x map-hifi reference.fa reads.fq > aln.sam
taf-minimap2 minimap2 -a -x sr reference.fa read1.fq read2.fq > aln.sam
```

Because `minimap2` is the default upstream command, option-leading minimap2
calls can also be written in the short form:

```sh
taf-minimap2 -x map-ont reference.fa reads.fq > aln.paf
taf-minimap2 -a -x splice reference.fa cdna_reads.fa > splice.sam
```

Build and reuse a minimap2 index:

```sh
taf-minimap2 minimap2 -x map-ont -d reference.map-ont.mmi reference.fa
taf-minimap2 minimap2 -a reference.map-ont.mmi reads.fq > aln.sam
```

Use assembly-to-reference alignment with CIGAR and `cs` tags:

```sh
taf-minimap2 minimap2 -cx asm5 --cs reference.fa assembly.fa > asm.paf
```

Use the official PAF helper script:

```sh
taf-minimap2 paftools.js stat asm.paf > asm.stats.txt
taf-minimap2 paftools.js view asm.paf > asm.view.txt
taf-minimap2 paftools.js gff2bed annotation.gff3 > junctions.bed
```

`paftools.js` is executable directly because the image includes `k8` in
`PATH`. You may also run it explicitly:

```sh
taf-minimap2 k8 /usr/local/bin/paftools.js version
```

## Package

```text
name: minimap2
command: taf-minimap2
version: 2.30-r1
kind: tool
image: ghcr.io/taffish/minimap2:2.30-r1
```

## Container

The container image is built from `docker/Dockerfile`. It starts from
`debian:12-slim`, downloads the upstream `v2.30` source archive from GitHub,
builds minimap2 with GCC, GNU Make, pthreads, libm, and zlib development
headers, and installs the compiled binary into `/usr/local/bin`.

The image includes:

```text
minimap2
paftools.js
k8
```

Runtime dependencies are intentionally small:

```text
bash
gzip
libgcc-s1
libstdc++6
zlib1g
```

The upstream man page and documentation are installed under:

```text
/usr/local/share/man/man1/minimap2.1
/usr/local/share/doc/minimap2/
```

This app intentionally does not bundle the Python binding `mappy`, Python,
Cython, samtools, bgzip/tabix, variant normalizers, visualization tools, or
large reference data. Minimap2 outputs PAF by default and SAM with `-a`; BAM,
CRAM, indexing, sorting, compression beyond ordinary gzip streams, and VCF
post-processing should be handled by dedicated TAFFISH tools or flows.

The image is built and validated for:

```text
linux/amd64
linux/arm64
```

Minimap2 requires SSE2 on x86 CPUs or NEON on ARM CPUs. The Dockerfile uses
the upstream x86 build path on `linux/amd64` and the upstream `arm_neon=1
aarch64=1` build path on `linux/arm64`.

The TAFFISH metadata declares a Docker smoke check:

```text
exist: minimap2
exist: paftools.js, k8, gzip, bash
test:  minimap2 reports upstream version 2.30-r1287
test:  minimap2 help is available and lists presets such as map-ont
test:  paftools.js reports the matching upstream version and command summary
test:  minimap2 and k8 link against zlib in the Debian runtime
test:  minimap2 can align a tiny read and emit SAM
test:  minimap2 can emit PAF with CIGAR/cs tags and paftools.js can read it
test:  minimap2 can build a tiny .mmi index and map gzip-compressed input
```

During TAFFISH Hub indexing, this smoke metadata verifies that the published
image exposes the expected command surface, reports the pinned upstream
version, and can run minimal local alignment and PAF-helper workflows.

## Upstream

- Project: minimap2
- Homepage and manual: <https://lh3.github.io/minimap2/>
- Source: <https://github.com/lh3/minimap2>
- Releases: <https://github.com/lh3/minimap2/releases>
- Release: <https://github.com/lh3/minimap2/releases/tag/v2.30>
- Upstream license: MIT
- Primary citation: Li 2018, doi:10.1093/bioinformatics/bty191,
  PMID:29750242
- Accuracy update citation: Li 2021, doi:10.1093/bioinformatics/btab705,
  PMID:34623391

## Maintainer Notes

Useful checks before publishing:

```sh
taf check
taf compile -- -x map-ont reference.fa reads.fq
taf publish --release --dry-run
docker build -t ghcr.io/taffish/minimap2:2.30-r1 -f docker/Dockerfile .
docker build --platform linux/amd64 -t ghcr.io/taffish/minimap2:2.30-r1-amd64-test -f docker/Dockerfile .
docker build --platform linux/arm64 -t ghcr.io/taffish/minimap2:2.30-r1-arm64-test -f docker/Dockerfile .
docker run --rm ghcr.io/taffish/minimap2:2.30-r1 minimap2 --version
docker run --rm ghcr.io/taffish/minimap2:2.30-r1 paftools.js version
```

The repository wrapper files are licensed under Apache-2.0. Upstream minimap2
is distributed under the MIT license, and third-party runtime components are
distributed under their own upstream licenses.
