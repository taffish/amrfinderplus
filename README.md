# taf-amrfinderplus

`taf-amrfinderplus` packages NCBI AMRFinderPlus `4.2.7`, a command-line
runtime for identifying acquired antimicrobial resistance genes,
resistance-associated point mutations, and selected virulence, biocide,
stress-response, heat, acid, and metal-resistance genes in bacterial protein
and/or assembled nucleotide sequences.

This app packages the AMRFinderPlus software runtime. AMRFinderPlus database
content is versioned separately and should be prepared explicitly by the user or
site administrator.

## Package Identity

- name: `amrfinderplus`
- command: `taf-amrfinderplus`
- version: `4.2.7-r1`
- kind: `tool`
- image: `ghcr.io/taffish/amrfinderplus:4.2.7-r1`
- native platform: `linux/amd64`
- upstream: AMRFinderPlus `4.2.7`
- upstream release: <https://github.com/ncbi/amr/releases/tag/amrfinder_v4.2.7>
- upstream binary SHA256: `68045a8bccdbe3c5dcdf941bebe2352ed419758a9914c41f48f0bbbd6fbade56`
- upstream license: Public Domain / United States Government Work

The app uses the official upstream Linux binary release. On arm64 hosts, Docker
or Podman runs the amd64 image through emulation; this is a runtime compatibility
mode, not native arm64 support.

## Install

```sh
taf install amrfinderplus
```

## Basic Usage

Show TAFFISH wrapper help:

```sh
taf-amrfinderplus --help
taf-amrfinderplus --version
taf-amrfinderplus --compile
```

Show upstream AMRFinderPlus help and software version:

```sh
taf-amrfinderplus -- --help
taf-amrfinderplus -- --version
taf-amrfinderplus amrfinder --help
taf-amrfinderplus amrfinder --version
```

Run against an explicitly prepared database:

```sh
DB="$HOME/.local/share/taffish/databases/amrfinderplus/data/latest"

taf-amrfinderplus \
  -- -p proteins.faa \
  --database "$DB" \
  --threads 8 \
  > amrfinder.tsv
```

Combine protein, GFF, and nucleotide inputs:

```sh
taf-amrfinderplus \
  -- -p proteins.faa \
  -g annotation.gff \
  -n contigs.fa \
  -O Escherichia \
  --plus \
  --database "$DB" \
  --threads 8 \
  > amrfinder-plus.tsv
```

Because this is a command-mode TAFFISH tool, the same runtime also exposes the
packaged helper commands:

```sh
taf-amrfinderplus amrfinder_update --help
taf-amrfinderplus amrfinder_index --help
taf-amrfinderplus stxtyper --help
taf-amrfinderplus blastn -version
taf-amrfinderplus hmmsearch -h
```

Use `taf-amrfinderplus -- ...` for option-leading arguments to the default
`amrfinder` command. For helper executables, prefer the explicit command form
such as `taf-amrfinderplus amrfinder_update ...`.

## Database Setup

This image does not bundle the AMRFinderPlus production database. The database
is curated and released independently from the software, and AMRFinderPlus
methods should report both the software version and the database version used.

Recommended personal setup:

```sh
mkdir -p ~/.local/share/taffish/databases/amrfinderplus
cd ~/.local/share/taffish/databases/amrfinderplus
taf-amrfinderplus amrfinder_update --database "$PWD/data"
```

This creates a database root like:

```text
~/.local/share/taffish/databases/amrfinderplus/data/
  latest -> YYYY-MM-DD.N
  YYYY-MM-DD.N/
```

Use the `latest` symlink or a specific dated database directory:

```sh
DB="$HOME/.local/share/taffish/databases/amrfinderplus/data/latest"
taf-amrfinderplus -- -p proteins.faa --database "$DB" > amrfinder.tsv
```

Recommended shared-site setup:

```sh
sudo mkdir -p /usr/local/share/taffish/databases/amrfinderplus
sudo chown "$(id -u):$(id -g)" /usr/local/share/taffish/databases/amrfinderplus
cd /usr/local/share/taffish/databases/amrfinderplus
taf-amrfinderplus amrfinder_update --database "$PWD/data"
sudo chmod -R a+rX /usr/local/share/taffish/databases/amrfinderplus
```

If rootful Docker leaves downloaded files owned by root on the host, fix
ownership after the update:

```sh
sudo chown -R "$(id -u):$(id -g)" ~/.local/share/taffish/databases/amrfinderplus
```

Use the corresponding shared path for site-wide databases.

For one-off databases outside the current working directory or backend-visible
home directory, mount the host directory explicitly and pass the mounted path:

```sh
TAFFISH_DOCKER_RUN_ARGS="-v /data/amrfinderplus-db:/amr-db:ro" \
  TAFFISH_CONTAINER_BACKEND=docker \
  taf-amrfinderplus -- -p proteins.faa --database /amr-db/latest
```

Use `TAFFISH_PODMAN_RUN_ARGS` for Podman and `TAFFISH_APPTAINER_RUN_ARGS` for
Apptainer. The database must be visible inside the selected container backend.

## Inputs

AMRFinderPlus accepts:

- `-p, --protein FILE`: protein FASTA
- `-n, --nucleotide FILE`: assembled nucleotide FASTA
- `-g, --gff FILE`: annotation GFF tying proteins to nucleotide coordinates

Protein-only, nucleotide-only, and combined modes are supported. Combined mode
with `-p`, `-g`, and `-n` provides the richest output. Use `-O/--organism` when
screening curated organism groups for point mutations and organism-specific
filtering.

## Outputs

The default output is a tab-delimited AMRFinderPlus report on stdout. Common
optional outputs include:

- `--protein_output FILE`: matched protein FASTA
- `--nucleotide_output FILE`: matched nucleotide FASTA
- `--mutation_all FILE`: all screened point-mutation positions
- `--print_node`: add hierarchy node identifiers

Exact columns depend on the selected options, database version, and whether
`--plus`, nucleotide mode, organism mode, or StxTyper integration is used.

## Runtime Contents

- `amrfinder`: default AMRFinderPlus command
- `amrfinder_update`: download and index AMRFinderPlus databases to a user path
- `amrfinder_index`: rebuild BLAST/HMMER indices for an existing database
- `stxtyper`: Stx operon typing helper packaged upstream with AMRFinderPlus
- `amr_report`, `fasta_check`, `gff_check`, and other upstream helper binaries
- BLAST+ commands including `blastn`, `blastp`, `blastx`, and `makeblastdb`
- HMMER commands including `hmmsearch`, `hmmscan`, and `hmmpress`

The upstream test fixtures are retained at `/opt/amrfinderplus/` and
`/opt/amrfinderplus/stx/test/` for smoke verification and debugging.

## Boundaries

- The image does not silently update or bundle the moving AMRFinderPlus
  production database.
- Smoke tests do not download a production database or validate full AMR
  scientific performance.
- `amrfinder -u` can update the default image-local database path, but that is
  not persistent across normal container runs. Prefer `amrfinder_update
  --database <host-visible-root>` and pass `--database <dated-dir-or-latest>`.
- The app does not infer phenotypic resistance; it reports gene and mutation
  presence/absence according to AMRFinderPlus and its database.
- The app is native `linux/amd64`; arm64 hosts use Docker/Podman emulation.

## Testing

The smoke suite covers:

- AMRFinderPlus software version and upstream help
- `amrfinder_update` and `amrfinder_index` help paths
- BLAST+ and HMMER runtime availability
- a real offline StxTyper fixture path
- a missing-database negative path for `amrfinder`

Full AMRFinderPlus AMR searches require a real AMRFinderPlus database and are
left to user/site validation with the selected database version.

## License and Citation

The TAFFISH app packaging code and documentation are licensed under
Apache-2.0.

AMRFinderPlus is a United States Government Work / public domain upstream
project. The upstream license and citation files are retained in the image at:

```text
/usr/local/share/licenses/amrfinderplus/LICENSE
/usr/local/share/licenses/amrfinderplus/CITATION.md
```

When reporting results, cite AMRFinderPlus and state both software and database
versions. Upstream recommends `amrfinder -V` for complete software/database
version reporting once a database is available.

Primary citation:

Feldgarden M, Brover V, Gonzalez-Escalona N, Frye JG, Haendiges J, Haft DH,
Hoffmann M, Pettengill JB, Prasad AB, Tillman GE, Tyson GH, Klimke W. 2021.
AMRFinderPlus and the Reference Gene Catalog facilitate examination of the
genomic links among antimicrobial resistance, stress response, and virulence.
Scientific Reports 11:12728. doi: `10.1038/s41598-021-91456-0`.
