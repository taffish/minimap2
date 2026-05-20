ARG MINIMAP2_VERSION=2.31
ARG MINIMAP2_INTERNAL_VERSION=2.31-r1302
ARG MINIMAP2_SOURCE_SHA256=c1351de6319c123369c2f4f37ba0ccf18c7ace47e2b1c0a35e30056b4a3bd9c9
ARG K8_VERSION=1.2
ARG K8_LINUX_64_SHA256=5cfc413ea59acb842a0f0241382e64dc543712b9529506a50a63ee93466e080e
ARG K8_LINUX_AARCH64_SHA256=e1ef93069d7d2fecd45a4a63213bd0dd2b26cbcad50103ae82c8c1d3fb871ce8
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS builder

ARG MINIMAP2_VERSION
ARG MINIMAP2_INTERNAL_VERSION
ARG MINIMAP2_SOURCE_SHA256
ARG K8_VERSION
ARG K8_LINUX_64_SHA256
ARG K8_LINUX_AARCH64_SHA256
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bzip2 \
            build-essential \
            ca-certificates \
            curl \
            zlib1g-dev; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/minimap2

RUN set -eux; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL \
      "https://github.com/lh3/minimap2/releases/download/v${MINIMAP2_VERSION}/minimap2-${MINIMAP2_VERSION}.tar.bz2" \
      -o minimap2.tar.bz2; \
    echo "${MINIMAP2_SOURCE_SHA256}  minimap2.tar.bz2" | sha256sum -c -; \
    tar -xjf minimap2.tar.bz2 --strip-components=1; \
    arch="$(uname -m)"; \
    case "${arch}" in \
      x86_64|amd64) make_flags="" ;; \
      aarch64|arm64) make_flags="arm_neon=1 aarch64=1" ;; \
      *) echo "Unsupported build architecture: ${arch}" >&2; exit 1 ;; \
    esac; \
    make -j"$(nproc)" ${make_flags}; \
    mkdir -p \
      /opt/minimap2/bin \
      /opt/minimap2/share/doc/minimap2 \
      /opt/minimap2/share/man/man1 \
      /opt/minimap2/share/licenses/minimap2 \
      /opt/minimap2/share/licenses/k8; \
    install -m 0755 minimap2 /opt/minimap2/bin/minimap2; \
    install -m 0755 misc/paftools.js /opt/minimap2/bin/paftools.js; \
    install -m 0644 README.md FAQ.md NEWS.md cookbook.md /opt/minimap2/share/doc/minimap2/; \
    install -m 0644 misc/README.md /opt/minimap2/share/doc/minimap2/README-js.md; \
    install -m 0644 minimap2.1 /opt/minimap2/share/man/man1/minimap2.1; \
    install -m 0644 LICENSE.txt /opt/minimap2/share/licenses/minimap2/LICENSE.txt; \
    case "${arch}" in \
      x86_64|amd64) \
        k8_url="https://conda.anaconda.org/bioconda/linux-64/k8-${K8_VERSION}-h6618dc6_3.tar.bz2"; \
        k8_sha="${K8_LINUX_64_SHA256}" ;; \
      aarch64|arm64) \
        k8_url="https://conda.anaconda.org/bioconda/linux-aarch64/k8-${K8_VERSION}-h7f4e536_3.tar.bz2"; \
        k8_sha="${K8_LINUX_AARCH64_SHA256}" ;; \
    esac; \
    curl --retry 5 --retry-delay 2 --retry-all-errors -fsSL "${k8_url}" -o k8.tar.bz2; \
    echo "${k8_sha}  k8.tar.bz2" | sha256sum -c -; \
    mkdir k8-pkg; \
    tar -xjf k8.tar.bz2 -C k8-pkg; \
    install -m 0755 k8-pkg/bin/k8 /opt/minimap2/bin/k8; \
    install -m 0644 k8-pkg/info/licenses/LICENSE.txt /opt/minimap2/share/licenses/k8/LICENSE.txt; \
    /opt/minimap2/bin/minimap2 --version | grep -Fx "${MINIMAP2_INTERNAL_VERSION}" >/dev/null; \
    PATH="/opt/minimap2/bin:${PATH}" /opt/minimap2/bin/paftools.js version | grep -Fx "${MINIMAP2_INTERNAL_VERSION}" >/dev/null

FROM debian:12-slim

ARG MINIMAP2_INTERNAL_VERSION
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            gzip \
            libgcc-s1 \
            libstdc++6 \
            zlib1g; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/minimap2/bin/ /usr/local/bin/
COPY --from=builder /opt/minimap2/share/doc/minimap2/ /usr/local/share/doc/minimap2/
COPY --from=builder /opt/minimap2/share/man/man1/minimap2.1 /usr/local/share/man/man1/minimap2.1
COPY --from=builder /opt/minimap2/share/licenses/minimap2/ /usr/local/share/licenses/minimap2/
COPY --from=builder /opt/minimap2/share/licenses/k8/ /usr/local/share/licenses/k8/

RUN set -eux; \
    minimap2 --version | grep -Fx "${MINIMAP2_INTERNAL_VERSION}" >/dev/null; \
    paftools.js version | grep -Fx "${MINIMAP2_INTERNAL_VERSION}" >/dev/null; \
    minimap2 --help 2>&1 | grep -F "Usage: minimap2" >/dev/null; \
    paftools.js 2>&1 | grep -F "Usage: paftools.js <command>" >/dev/null; \
    paftools.js sim2bed 2>&1 | grep -F "Usage: paftools.js sim2bed <sim.txt>" >/dev/null; \
    paftools.js badread2fa 2>&1 | grep -F "Usage: paftools.js badread2fa <ref.fa.fai> <badread.fq>" >/dev/null; \
    ldd "$(command -v minimap2)" | grep -F "libz" >/dev/null; \
    ldd "$(command -v k8)" | grep -F "libz" >/dev/null

RUN set -eux; \
    mkdir -p /tmp/minimap2-check; \
    cd /tmp/minimap2-check; \
    printf '>ref\nGATTACAGTCGATCGTACCTGACCTAGGATCGATGCTAGCTTACGATCGGATCCGTAGCTAGTCCGATGACCTTACGGATCGTAGCTACGATTCGACCTAGGTCAGTACGATCGATGCTAGGCTAACGTCGATACGGT\n' > ref.fa; \
    printf '>read1\nGTCGATCGTACCTGACCTAGGATCGATGCTAGCTTACGATCGGATCCGTAGCTAGTCCGATGACCTTACG\n' > reads.fa; \
    minimap2 -a -k9 -w5 ref.fa reads.fa > aln.sam; \
    grep -F "@SQ" aln.sam >/dev/null; \
    grep -F "read1" aln.sam >/dev/null; \
    minimap2 -c --cs -k9 -w5 ref.fa reads.fa > aln.paf; \
    grep -F "cg:Z:" aln.paf >/dev/null; \
    paftools.js stat aln.paf > stat.txt; \
    test -s stat.txt; \
    minimap2 -k9 -w5 -d ref.mmi ref.fa; \
    minimap2 ref.mmi reads.fa > indexed.paf; \
    grep -F "read1" indexed.paf >/dev/null; \
    gzip -c reads.fa > reads.fa.gz; \
    minimap2 ref.fa reads.fa.gz > gz.paf; \
    grep -F "read1" gz.paf >/dev/null; \
    cd /; \
    rm -rf /tmp/minimap2-check

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=minimap2
