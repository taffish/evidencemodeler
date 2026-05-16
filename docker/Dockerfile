ARG EVM_VERSION=2.1.0
ARG EVM_TAG=EVidenceModeler-v2.1.0
ARG EVM_COMMIT=8eb4fec90f1c01c8e8f97ebb0e745bd9832634fa
ARG PARAFly_COMMIT=44487e0f4f14e8adb0074356c3c7206174a629df

FROM debian:12-slim AS builder

ENV DEBIAN_FRONTEND=noninteractive
ARG EVM_VERSION
ARG EVM_TAG
ARG EVM_COMMIT
ARG PARAFly_COMMIT

RUN set -eux; \
    for attempt in 1 2 3; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            ca-certificates \
            g++ \
            gcc \
            git \
            make; then \
        break; \
      fi; \
      if [ "$attempt" = "3" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build

RUN set -eux; \
    git clone --recursive --branch "${EVM_TAG}" --depth 1 \
      https://github.com/EVidenceModeler/EVidenceModeler.git evidencemodeler; \
    cd evidencemodeler; \
    test "$(git rev-parse HEAD)" = "${EVM_COMMIT}"; \
    git submodule update --init --recursive; \
    test "$(git -C plugins/ParaFly rev-parse HEAD)" = "${PARAFly_COMMIT}"; \
    sed -i 's/AM_CXXFLAGS=-m64/AM_CXXFLAGS=/' plugins/ParaFly/configure; \
    touch plugins/ParaFly/aclocal.m4 \
      plugins/ParaFly/config.h.in \
      plugins/ParaFly/configure \
      plugins/ParaFly/Makefile.in \
      plugins/ParaFly/src/Makefile.in; \
    EVM_BUILD_VERSION="${EVM_VERSION}" perl -0pi -e 's/my \$VERSION = "EVidenceModeler-v2\.0\.0";/my \$VERSION = "EVidenceModeler-v$ENV{EVM_BUILD_VERSION}";/' EVidenceModeler; \
    make; \
    test -x plugins/ParaFly/bin/ParaFly; \
    mkdir -p /opt/evidencemodeler; \
    cp -a \
      Changelog.txt \
      Docker \
      EVidenceModeler \
      EvmUtils \
      LICENSE.txt \
      PerlLib \
      README.md \
      plugins \
      testing \
      /opt/evidencemodeler/; \
    /opt/evidencemodeler/EVidenceModeler --version 2>&1 | grep -F "EVidenceModeler-v${EVM_VERSION}" >/dev/null; \
    /opt/evidencemodeler/plugins/ParaFly/bin/ParaFly 2>&1 | grep -F "ParaFly" >/dev/null

FROM debian:12-slim

ENV DEBIAN_FRONTEND=noninteractive
ARG EVM_VERSION

RUN set -eux; \
    for attempt in 1 2 3; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            coreutils \
            findutils \
            grep \
            libbio-perl-perl \
            libgomp1 \
            libstdc++6 \
            liburi-perl \
            perl \
            python-is-python3 \
            python3; then \
        break; \
      fi; \
      if [ "$attempt" = "3" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/evidencemodeler /opt/evidencemodeler

ENV EVM_HOME=/opt/evidencemodeler
ENV EUK_MODULES=/opt/evidencemodeler/PerlLib
ENV PERL5LIB=/opt/evidencemodeler/PerlLib
ENV PATH=/opt/evidencemodeler:/opt/evidencemodeler/EvmUtils:/opt/evidencemodeler/EvmUtils/misc:/opt/evidencemodeler/EvmUtils/misc/GFF2_toolkit:/opt/evidencemodeler/plugins/ParaFly/bin:${PATH}

RUN set -eux; \
    EVidenceModeler --version 2>&1 | grep -F "EVidenceModeler-v${EVM_VERSION}" >/dev/null; \
    EVidenceModeler --help 2>&1 | grep -F "Evidence Modeler" >/dev/null; \
    ParaFly 2>&1 | grep -F "ParaFly" >/dev/null; \
    command -v partition_EVM_inputs.pl >/dev/null; \
    command -v write_EVM_commands.pl >/dev/null; \
    command -v recombine_EVM_partial_outputs.pl >/dev/null; \
    command -v convert_EVM_outputs_to_GFF3.pl >/dev/null; \
    command -v gff3_file_to_proteins.pl >/dev/null; \
    command -v gene_gff3_to_bed.pl >/dev/null; \
    command -v augustus_GFF3_to_EVM_GFF3.pl >/dev/null; \
    command -v miniprot_GFF_2_EVM_GFF3.py >/dev/null; \
    command -v BPbtab.pl >/dev/null; \
    command -v prepare_Jigsaw_formats.pl >/dev/null; \
    command -v gff3_genes_to_gff2.pl >/dev/null; \
    test "${EUK_MODULES}" = "/opt/evidencemodeler/PerlLib"; \
    perl -MDB_File -MURI::Escape -MBio::SearchIO -e 1; \
    python -c 'import sys; assert sys.version_info[0] == 3'; \
    prepare_Jigsaw_formats.pl -h 2>&1 | grep -F -- "--template_gff3_file" >/dev/null; \
    gff3_genes_to_gff2.pl 2>&1 | grep -F "usage" >/dev/null; \
    mkdir -p /tmp/evidencemodeler-smoke; \
    cp -a /opt/evidencemodeler/testing/. /tmp/evidencemodeler-smoke/; \
    cd /tmp/evidencemodeler-smoke; \
    EVidenceModeler \
      --sample_id smalltest \
      --genome genome.fasta \
      --weights weights.txt \
      --gene_predictions gene_predictions.gff3 \
      --protein_alignments protein_alignments.gff3 \
      --transcript_alignments transcript_alignments.gff3 \
      --segmentSize 100000 \
      --overlapSize 10000 \
      --CPU 1 >/tmp/evidencemodeler-smoke.log 2>&1; \
    test -s smalltest.EVM.gff3; \
    test -s smalltest.EVM.pep; \
    test -s smalltest.EVM.cds; \
    test -s smalltest.EVM.bed; \
    grep -F "evm.TU" smalltest.EVM.gff3 >/dev/null; \
    rm -rf /tmp/evidencemodeler-smoke /tmp/evidencemodeler-smoke.log

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=evidencemodeler
