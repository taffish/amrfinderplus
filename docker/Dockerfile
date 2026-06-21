FROM ubuntu:24.04

LABEL maintainer="taffish@163.com"

ARG AMRFINDERPLUS_VERSION=4.2.7
ARG AMRFINDERPLUS_RELEASE_TAG=amrfinder_v4.2.7
ARG AMRFINDERPLUS_SHA256=68045a8bccdbe3c5dcdf941bebe2352ed419758a9914c41f48f0bbbd6fbade56
ARG AMRFINDERPLUS_URL=https://github.com/ncbi/amr/releases/download/amrfinder_v4.2.7/amrfinder_binaries_v4.2.7.tar.gz

ENV DEBIAN_FRONTEND=noninteractive
ENV LANG=C
ENV LC_ALL=C
ENV PATH=/opt/amrfinderplus:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

ENTRYPOINT []
CMD []
SHELL ["/bin/sh", "-c"]

RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
      bash \
      ca-certificates \
      curl \
      diffutils \
      gzip \
      hmmer \
      libstdc++6 \
      ncbi-blast+ \
      tar; \
    rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    tmp=/tmp/amrfinderplus.tar.gz; \
    curl -fsSL -o "${tmp}" "${AMRFINDERPLUS_URL}"; \
    echo "${AMRFINDERPLUS_SHA256}  ${tmp}" | sha256sum -c -; \
    mkdir -p /opt/amrfinderplus /usr/local/share/licenses/amrfinderplus; \
    tar -xzf "${tmp}" -C /opt/amrfinderplus; \
    rm -f "${tmp}"; \
    curl -fsSL -o /usr/local/share/licenses/amrfinderplus/LICENSE \
      "https://raw.githubusercontent.com/ncbi/amr/${AMRFINDERPLUS_RELEASE_TAG}/LICENSE"; \
    curl -fsSL -o /usr/local/share/licenses/amrfinderplus/CITATION.md \
      "https://raw.githubusercontent.com/ncbi/amr/${AMRFINDERPLUS_RELEASE_TAG}/CITATION.md"; \
    chmod 0755 \
      /opt/amrfinderplus/amr_report \
      /opt/amrfinderplus/amrfinder \
      /opt/amrfinderplus/amrfinder_index \
      /opt/amrfinderplus/amrfinder_update \
      /opt/amrfinderplus/disruption2genesymbol \
      /opt/amrfinderplus/dna_mutation \
      /opt/amrfinderplus/fasta2parts \
      /opt/amrfinderplus/fasta_check \
      /opt/amrfinderplus/fasta_extract \
      /opt/amrfinderplus/gff_check \
      /opt/amrfinderplus/mutate \
      /opt/amrfinderplus/stxtyper \
      /opt/amrfinderplus/stx/stxtyper; \
    test "$(cat /opt/amrfinderplus/version.txt)" = "${AMRFINDERPLUS_VERSION}"

RUN set -eux; \
    amrfinder --version 2>&1 | grep -Fx "${AMRFINDERPLUS_VERSION}" >/dev/null; \
    amrfinder --help 2>&1 | grep -F "Identify AMR and virulence genes" >/dev/null; \
    { amrfinder_update --help 2>&1 || true; } | grep -F "amrfinder_update" >/dev/null; \
    { amrfinder_index --help 2>&1 || true; } | grep -F "amrfinder_index" >/dev/null; \
    blastn -version 2>&1 | grep -F "blastn:" >/dev/null; \
    blastp -version 2>&1 | grep -F "blastp:" >/dev/null; \
    blastx -version 2>&1 | grep -F "blastx:" >/dev/null; \
    makeblastdb -version 2>&1 | grep -F "makeblastdb:" >/dev/null; \
    hmmsearch -h 2>&1 | grep -F "# HMMER" >/dev/null; \
    hmmpress -h 2>&1 | grep -F "# HMMER" >/dev/null

RUN set -eux; \
    tmp=/tmp/taf-amrfinderplus-stxtyper; \
    rm -rf "${tmp}"; \
    mkdir -p "${tmp}"; \
    cd /opt/amrfinderplus/stx; \
    stxtyper --debug --nucleotide_output "${tmp}/basic.nuc_out" -n test/basic.fa > "${tmp}/basic.tsv"; \
    diff -q test/basic.expected "${tmp}/basic.tsv"; \
    diff -q test/basic.nuc_out.expected "${tmp}/basic.nuc_out"; \
    rm -rf "${tmp}"

RUN set -eux; \
    tmp=/tmp/taf-amrfinderplus-missing-db; \
    rm -rf "${tmp}"; \
    mkdir -p "${tmp}"; \
    printf '>tiny\nMKKFFDSRREQQLKELNQ\n' > "${tmp}/tiny.faa"; \
    if amrfinder -p "${tmp}/tiny.faa" --database "${tmp}/no-db" > "${tmp}/run.log" 2>&1; then \
      cat "${tmp}/run.log" >&2; \
      exit 1; \
    fi; \
    grep -Ei "database|directory|No such|not found" "${tmp}/run.log" >/dev/null; \
    rm -rf "${tmp}"

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=amrfinderplus
