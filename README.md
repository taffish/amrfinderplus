# AMRFinderPlus

AMRFinderPlus reports reference matches and annotations for sequence records.

NCBI Antimicrobial Resistance Gene Finder Plus (AMRFinderPlus) is developed by the [NCBI Antimicrobial Resistance Gene Finder Plus (AMRFinderPlus) project](https://www.ncbi.nlm.nih.gov/pathogens/antimicrobial-resistance/AMRFinder/). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `amrfinderplus` · `4.2.22-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/amrfinderplus/4.2.22-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/amrfinderplus) and [GHCR](https://github.com/taffish/amrfinderplus/pkgs/container/amrfinderplus).

**[Installation](#installation) · [Data and Databases](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**AMRFinderPlus 4.2.22** runs as `amrfinder`. The image includes upstream companion programs and support files. The main database is separate and has its own version. The image also supplies the maintenance commands `amrfinder_update` for network downloads and `amrfinder_index` for local indexes. To select either command, give its name after the launcher.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`.

```sh
taf update
taf install amrfinderplus 4.2.22-r1
```

## Data and Databases

<details>
<summary>Database Setup</summary>

#### Resource classification and boundary

AMRFinderPlus databases are a separate, independently versioned public
resource, not part of this image. They are a shared-download resource: the
database format version (`database_format_version.txt`, `4.2.0` for the
database files used by this release) is distinct from the software version
(`4.2.22`) and from the dated database content version
(`YYYY-MM-DD.N`). Methods and reports should state both the software and
database versions.

The official database index is:

<https://ftp.ncbi.nlm.nih.gov/pathogen/Antimicrobial_resistance/AMRFinderPlus/database/>

It provides dated version directories and a `latest` link. Upstream database
files are public-domain United States Government Work material as described by
NCBI; follow the upstream database documentation and cite the source. This
image does not bundle a production database; use the upstream downloader
explicitly when a database is needed.

#### Personal installation

Use a writable directory under your home or working directory; the wrapper
mounts home and the current working directory by default:

```sh
mkdir -p ~/.local/share/taffish/databases/amrfinderplus
cd ~/.local/share/taffish/databases/amrfinderplus
taf-amrfinderplus amrfinder_update --database "$PWD/data"
```

`amrfinder_update --database DIR` creates a root containing one directory per
dated database version and a `latest` link. The command performs a network
download from the official NCBI HTTPS endpoint, stages files in the target
directory and runs `amrfinder_index` on the new version. A failed or
interrupted download can leave a partial directory; check the directory and
re-run with a fresh target or upstream `--force_update` only when overwriting
is intended. Running the update again against a root that already contains the
latest version reports the existing version and skips the download; the
command does not silently replace an existing complete version without
`--force_update`.

The default native path is `/opt/amrfinderplus/data` inside the image. That
path is not persistent across normal container runs; always pass an explicit
writable host directory with `--database` (or run `amrfinder_update` through
the wrapper as shown).

After setup, pass either the `latest` link or a dated directory explicitly:

```sh
DB="$HOME/.local/share/taffish/databases/amrfinderplus/data/latest"
taf-amrfinderplus -- -p proteins.faa --database "$DB" > report.tsv
taf-amrfinderplus amrfinder_index "$HOME/.local/share/taffish/databases/amrfinderplus/data/YYYY-MM-DD.N"
```

#### Shared site installation

An administrator can prepare one shared root and let ordinary users reuse it
read-only:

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

Users should mount the shared root read-only when it is outside the default
mounted paths:

```sh
TAFFISH_DOCKER_RUN_ARGS="-v /usr/local/share/taffish/databases/amrfinderplus:/amr-db:ro" \
  TAFFISH_CONTAINER_BACKEND=docker \
  taf-amrfinderplus -- -p proteins.faa --database /amr-db/data/latest

TAFFISH_PODMAN_RUN_ARGS="-v /usr/local/share/taffish/databases/amrfinderplus:/amr-db:ro" \
  TAFFISH_CONTAINER_BACKEND=podman \
  taf-amrfinderplus -- -p proteins.faa --database /amr-db/data/latest

TAFFISH_APPTAINER_RUN_ARGS="--bind /usr/local/share/taffish/databases/amrfinderplus:/amr-db:ro" \
  TAFFISH_CONTAINER_BACKEND=apptainer \
  taf-amrfinderplus -- -p proteins.faa --database /amr-db/data/latest
```

The database root must be visible inside the selected backend; do not assume a
host path outside home or the current directory is mounted automatically.
`amrfinder_index` can rebuild BLAST/HMMER indices for a copied or prepared
database directory with `--blast_bin`/`--hmmer_bin` overrides when needed.

#### Database evidence boundary

Index smoke and the Dockerfile self-check are offline and do not download or
bundle a production database. They verify command availability, version
identity, the offline StxTyper fixture path and the missing-database negative
path. Full database downloads, database version compatibility and production
analysis runs are explicit user/site operations; report the selected database
version with results.

</details>

<details>
<summary>Resources, Databases, and Platform</summary>

- Software resource: upstream AMRFinderPlus `4.2.22` binary release, verified
  by the SHA256 above; StxTyper `1.0.45` is bundled inside that release.
- Data resource: user/site-managed AMRFinderPlus database root with dated
  directories and a `latest` link; not bundled and not pinned by this image.
- Native platform: `linux/amd64` only. No arm64 image is built or claimed.
- Threads: controlled by `--threads` on `amrfinder`/`stxtyper`; database
  indexing runs through upstream BLAST+/HMMER commands.
- Persistent state: only user-requested report/output files and a user-selected
  writable database root. Temporary working files use `/tmp` or `$TMPDIR` and
  are removed by the upstream programs; `--log FILE` changes diagnostics and
  temporary-file retention as documented by upstream help.
- Network: required only when the user explicitly runs `amrfinder_update` (or
  upstream `amrfinder -u/--update`); ordinary searches and smoke tests are
  offline.

</details>

## Quick Start

Check the native AMRFinderPlus command reference.

```sh
taf-amrfinderplus-v4.2.22-r1 amrfinder --help
```

Read the native usage text in the terminal. The launcher has a separate help page.

## Usage

### Basic Usage

Show TAFFISH wrapper help, version and compile preview:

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

taf-amrfinderplus -- -p proteins.faa --database "$DB" --threads 8 > report.tsv
taf-amrfinderplus -- -n contigs.fa --database "$DB" > report.tsv
taf-amrfinderplus -- -p proteins.faa -g annotation.gff -n contigs.fa \
  -O Escherichia --plus --database "$DB" --threads 8 > combined.tsv
```

Write named output files and additional result tables:

```sh
taf-amrfinderplus -- -p proteins.faa --plus --name sample1 \
  --output report.tsv --protein_output hits.faa --database "$DB"
taf-amrfinderplus -- -n contigs.fa -O Escherichia \
  --mutation_all mutations.tsv --nucleotide_output hits.fna --database "$DB"
```

Because this is a command-mode TAFFISH tool, the same runtime exposes the
packaged helper commands:

```sh
taf-amrfinderplus amrfinder_update --help
taf-amrfinderplus amrfinder_index --help
taf-amrfinderplus stxtyper --help
taf-amrfinderplus blastn -version
taf-amrfinderplus hmmsearch -h
```

Use `taf-amrfinderplus -- ...` for option-leading arguments to the default
`amrfinder` command. For helper executables, use the explicit command form,
for example `taf-amrfinderplus amrfinder_update ...` or
`taf-amrfinderplus stxtyper ...`.

### Backend Usage and Capability Matrix

The command line is backend-neutral when inputs are under the working directory
or home directory. Host paths outside those defaults need an explicit mount.
`TAFFISH_DOCKER_RUN_ARGS`, `TAFFISH_PODMAN_RUN_ARGS` and
`TAFFISH_APPTAINER_RUN_ARGS` are optional machine/site/run settings.

| Capability | Docker | Podman | Apptainer | Validation and boundary |
| --- | --- | --- | --- | --- |
| External database directory bind | `TAFFISH_DOCKER_RUN_ARGS="-v /data/amr-db:/amr-db:ro" taf-amrfinderplus -- -p proteins.faa --database /amr-db/latest` | `TAFFISH_PODMAN_RUN_ARGS="-v /data/amr-db:/amr-db:ro" taf-amrfinderplus -- -p proteins.faa --database /amr-db/latest` | `TAFFISH_APPTAINER_RUN_ARGS="--bind /data/amr-db:/amr-db:ro" taf-amrfinderplus -- -p proteins.faa --database /amr-db/latest` | Native `linux/amd64` Docker/Podman/Apptainer checks use actual host binds; read-only directory access is validated. |
| Root filesystem and scratch writes | Direct smoke passes with read-only root, non-root UID and `/tmp` scratch; wrapper writes only user-requested outputs and launcher history state outside the image. | Same read-only root check with rootless mapping; scratch under `/tmp`. | Read-only SIF with contained clean environment and per-command disk workdir; no writes to `/opt/amrfinderplus`. | Write map: explicit user outputs in working directory or named paths, ephemeral `/tmp` scratch, and user-selected writable database root for update/index. |
| Declaration and emulation | Declared native platform is `linux/amd64`; Docker on arm64 hosts uses amd64 emulation. | Declared native platform is `linux/amd64`; Podman on arm64 hosts uses amd64 emulation. | Native `linux/amd64` SIF from the same OCI image is tested. | Native platform and backend evidence are recorded separately; emulation is not counted as native arm64 evidence. |

The wrapper encodes `--platform linux/amd64` for Docker/Podman because the
upstream binaries and the image are x86-64 only.

### Command Mode

`taf-amrfinderplus -- ARGS...` forwards option-leading arguments to the default
`amrfinder` executable. A non-option-leading first word selects that executable
inside the same container, for example
`taf-amrfinderplus amrfinder_update --help`, `taf-amrfinderplus stxtyper ...`
or `taf-amrfinderplus blastn -version`.

Use `taf-amrfinderplus -- --help` and `taf-amrfinderplus -- --version` for the
default upstream command. `taf-amrfinderplus --help` and
`taf-amrfinderplus --version` are wrapper help and wrapper identity.

### TAFFISH help

```sh
taf-amrfinderplus-v4.2.22-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/amrfinderplus/4.2.22-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Inputs

| Input | Meaning | Notes |
| --- | --- | --- |
| `-p, --protein FILE` | Protein FASTA | Accepted in protein-only or combined mode; gzip input is supported. |
| `-n, --nucleotide FILE` | Assembled nucleotide FASTA | Accepted in nucleotide-only or combined mode; gzip input is supported. |
| `-g, --gff FILE` | Protein feature locations | Use with `-p` and `-n` for combined mode; the annotation format is selected by `-a/--annotation_format`. |
| `-u, --update` | Update the default database directory | Standalone update mode; cannot be combined with `-p`/`-n` or `--database`. Prefer `amrfinder_update --database` for a persistent host root. |
| `-U, --force_update` | Force update the default database directory | Same standalone restrictions as `-u/--update`; forces the default-directory update. |
| `-O, --organism NAME` | Taxonomy group | Selects organism-specific point-mutation screening and reporting context; list names with `--list_organisms`. |
| `-d, --database DIR` | Database directory | Pass a dated database directory or its `latest` link. If omitted, native behavior uses `$AMRFINDER_DB` or the default database location. |
| `-l, --list_organisms` | Print available taxonomy groups | Query form; combine with a database path when required by the installed version. |
| `-V, --database_version` | Print database identity | Reports database version and software version; do not combine with input `-p`/`-n`. |
| `--plus` | Include additional database categories | Extends report rows according to database entries and organism context. |
| `--mutation_all FILE` | Write all screened point-mutation positions | Intended with `-O/--organism`; writes point-mutation rows to the named file. |
| `-o, --output FILE` | Write report to a file | Without this option the report goes to stdout. |
| `--protein_output FILE` | Write matched protein regions | FASTA output at the named path. |
| `--nucleotide_output FILE` | Write matched nucleotide regions | FASTA output at the named path. |
| `--nucleotide_flank5_output FILE` | Write matched nucleotide regions with 5-prime flanks | Use `--nucleotide_flank5_size` to set flank length. |
| `--nucleotide_flank5_size N` | 5-prime flank length | Default is 0. |
| `--name NAME` | Add a fixed first column | Adds the given text to each report row. |
| `--print_node` | Add hierarchy node column | Adds family hierarchy information to report rows. |
| `--blast_bin DIR` | BLAST+ binary directory override | Directory containing the BLAST+ tools; default is the packaged `$BLAST_BIN` resolution. |
| `--hmmer_bin DIR` | HMMER binary directory override | Directory containing the HMMER tools. |
| `--pgap` | Mark inputs as NCBI PGAP products | Equivalent to `--annotation_format pgap`; conflicts with other GFF types. |
| `--gpipe_org` | Use NCBI GPipe organism names | Looks up the taxonomy group through the database `gpipe_taxgroup` mapping. |
| `--parm TEXT` | `amr_report` testing parameters | Pass through testing switches such as `-nosame -noblast -skip_hmm_check -bed`. |
| `--threads N` | Maximum thread count | Default is 4. |
| `--debug` | Enable integrity checks | Emits additional diagnostic information. |
| `--log FILE` | Append an error log file | Opened at application start; suppresses deletion of temporary files. |
| `-q, --quiet` | Suppress messages to stderr | Report output is unaffected. |
| `-a, --annotation_format FORMAT` | GFF annotation format | Supported values are listed by `amrfinder --help`; default is `genbank`. |
| `-i, --ident_min NUM` | Minimum identity threshold | Range 0..1; `-1` uses curated/database thresholds when present, 0.9 otherwise. |
| `-c, --coverage_min NUM` | Minimum coverage threshold | Range 0..1; default is 0.5. |
| `-t, --translation_table N` | NCBI genetic code | Default is 11. |
| `--report_common`, `--report_all_equal` | Reporting controls | Modify which database-common or equally scoring matches are reported. |

Run `taf-amrfinderplus -- --help`, `taf-amrfinderplus amrfinder_update --help`,
`taf-amrfinderplus amrfinder_index --help` and `taf-amrfinderplus stxtyper --help`
for the full upstream option text, defaults and temporary-directory behavior.
`taf-amrfinderplus --compile [ARGS...]` prints the generated wrapper shell for
the default preview or with forwarded argument words; it never executes them.

### Outputs

The default report is tab-delimited text on stdout or written with
`-o/--output`. Its columns depend on the selected options and database version.
Typical columns include `Protein id`, `Contig id`, `Start`, `Stop`, `Strand`,
`Element symbol`, `Element name`, `Scope`, `Type`, `Subtype`, `Class`,
`Subclass`, `Method`, `Target length`, `Reference sequence length`,
`% Coverage of reference`, `% Identity to reference`, `Alignment length`,
`Closest reference accession`, `Closest reference name`, `HMM accession`,
`HMM description` and, when requested, `Hierarchy node`.

Named output files include the report (`--output`), matched protein
(`--protein_output`) and nucleotide (`--nucleotide_output`,
`--nucleotide_flank5_output`) FASTA files, and all screened point-mutation rows
(`--mutation_all`). Existing named destinations may be replaced by upstream
behavior; write to a fresh path if an earlier result must be preserved.
Upstream exit status, diagnostics and stderr messages are passed through
unchanged.

## Technical Details

Release: [v4.2.22-r1](https://github.com/taffish/amrfinderplus/tree/v4.2.22-r1) · [Package manifest](https://github.com/taffish/amrfinderplus/blob/d5200a1b49b8a43797c870ad7fc3c71ab1cb6060/taffish.toml) · Image: `ghcr.io/taffish/amrfinderplus:4.2.22-r1`

<details>
<summary>Package overview</summary>

`taf-amrfinderplus` packages NCBI AMRFinderPlus `4.2.22`, a command-line
runtime that matches protein or assembled nucleotide sequences against a
user-managed AMRFinderPlus database and writes a tab-delimited report of
reference gene and point-mutation matches.

This app packages the AMRFinderPlus software runtime, helper executables and
their BLAST+/HMMER runtime dependencies. AMRFinderPlus database content is
released independently and is prepared explicitly by the user or site
administrator.

</details>

<details>
<summary>Package Identity</summary>

- name: `amrfinderplus`
- command: `taf-amrfinderplus`
- kind: `tool`
- version: `4.2.22-r1`
- license: `Apache-2.0` (packaging)
- image: `ghcr.io/taffish/amrfinderplus:4.2.22-r1`
- native platform: `linux/amd64`
- upstream: NCBI AMRFinderPlus `4.2.22`
- upstream tag: `amrfinder_v4.2.22`
- upstream commit: `853c45a85a2ebf633e20518cc401234910273395`
- upstream release: <https://github.com/ncbi/amr/releases/tag/amrfinder_v4.2.22>
- upstream asset: `amrfinder_binaries_v4.2.22.tar.gz`
- upstream binary SHA256:
  `2c82f48105f909b9a055eb013dceb6997a34865482fd30ba1d27fe0faebe81e5`
- bundled StxTyper version: `1.0.45` (`stxtyper --version`)
- upstream license: Public Domain / United States Government Work

The app installs the official upstream Linux binary release. The ELF
executables are x86-64, so the native image platform is `linux/amd64`. On arm64
hosts, Docker or Podman runs the amd64 image through emulation; that is a
runtime compatibility mode, not native arm64 support.

</details>

<details>
<summary>What This App Packages</summary>

AMRFinderPlus screens protein FASTA input, assembled nucleotide FASTA input, or
both together with a GFF annotation and a prepared AMRFinderPlus database. It
uses BLAST+ and HMMER to compare sequences against the database, applies the
database hierarchy and thresholds, and reports matching reference elements,
point mutations and per-hit statistics in a tab-delimited table.

The image includes the upstream AMRFinderPlus executable set, the StxTyper
typing helper and its bundled `stx` data, plus the BLAST+ and HMMER commands
called by the upstream workflow. The database is not included.

</details>

<details>
<summary>Scope</summary>

This app supports:

- protein, nucleotide and combined protein/GFF/nucleotide searches with
  `amrfinder` against an explicitly selected database directory;
- organism selection, point-mutation reporting, optional output files and
  threshold/thread/name/hierarchy options exposed by `amrfinder --help`;
- database download and indexing into a writable root with `amrfinder_update`
  and re-indexing of an existing database directory with `amrfinder_index`;
- StxTyper typing runs with `stxtyper`;
- command-mode access to the packaged helpers, including `blastn`, `blastp`,
  `blastx`, `tblastn`, `makeblastdb`, `hmmsearch`, `hmmscan` and `hmmpress`.

This app does not:

- bundle, pin or silently move a production AMRFinderPlus database;
- infer phenotypes from reported reference matches;
- provide native `linux/arm64` images;
- replace the upstream command-line interfaces or their diagnostics.

</details>

<details>
<summary>Container Contents</summary>

- `amrfinder`: default AMRFinderPlus search and report command.
- `amrfinder_update`: download and index an AMRFinderPlus database into a
  writable root directory.
- `amrfinder_index`: rebuild BLAST/HMMER indices for an existing database
  directory.
- `stxtyper`: Stx operon typing helper; bundled data are under
  `/opt/amrfinderplus/stx/`.
- `amr_report`, `disruption2genesymbol`, `dna_mutation`, `fasta2parts`,
  `fasta_check`, `fasta_extract`, `gff_check`, `mutate`: upstream helper
  executables called by the main workflow.
- BLAST+ commands (`blastn`, `blastp`, `blastx`, `tblastn`, `makeblastdb`) and
  HMMER commands (`hmmsearch`, `hmmscan`, `hmmpress`) from the Ubuntu packages.
- `curl`, `gzip`/`gunzip`, `tar`, `diff`, `bash` and `sh` runtime utilities,
  and the libcurl shared library required by `amrfinder_update`.
- Upstream test fixtures are retained under `/opt/amrfinderplus/` and
  `/opt/amrfinderplus/stx/test/` for offline verification and debugging.

</details>

<details>
<summary>Installation notes and alternatives</summary>

```sh
taf install amrfinderplus
```

</details>

<details>
<summary>Boundaries</summary>

- The image does not silently update or bundle the moving AMRFinderPlus
  production database.
- `amrfinder -u` updates the default image-local database location, which is
  not persistent across normal container runs. Prefer
  `amrfinder_update --database <host-visible-root>` and pass
  `--database <dated-dir-or-latest>`.
- The app reports reference matches; it does not infer phenotypes, clinical
  meaning or biological conclusions.
- The upstream database format version and the software version are distinct;
  keep both in reports and methods.
- Paper/scientific validation of a selected database and production datasets is
  outside the image smoke scope; use the database version and evidence
  boundaries above.
- Upstream option parsing, output columns, exit codes and diagnostics are
  preserved by the thin wrapper. No upstream algorithm or default is modified.

#### Known upstream issue: apostrophe in amrfinder input FASTA paths

AMRFinderPlus 4.2.22 has an upstream file-probing defect for `amrfinder`
input FASTA paths that contain an apostrophe (`'`). The same failure is
observed with the native upstream binary and with the final wrapper when the
path word reaches the program.

- Affected command: `amrfinder` with `-p/--protein` or `-n/--nucleotide` input
  FASTA paths (for example `quote's.faa`).
- Trigger: an input FASTA path containing an apostrophe (`'`).
- Consequence: the program exits non-zero with `Cannot open file ... to get
  file size` and writes no report.
- Workaround and verification: copy or rename the input to a path without
  apostrophes, rerun the command, and check the exit status and report before
  reuse. Output paths and `--name` values containing apostrophes are accepted
  when properly quoted. `stxtyper` does not have this input-path defect.

</details>

<details>
<summary>Testing</summary>

Direct container smoke covers (without invoking the TAFFISH wrapper):

- command existence for the AMRFinderPlus executable set, StxTyper, BLAST+,
  HMMER and shell utilities;
- upstream `amrfinder --version`/`--help`, `amrfinder_update`,
  `amrfinder_index` and `stxtyper --version` markers;
- BLAST+ (`blastn`, `blastp`, `blastx`, `tblastn`, `makeblastdb`) and HMMER
  (`hmmsearch`, `hmmpress`) version/help markers;
- an offline StxTyper fixture run using a copied `/tmp` scratch directory;
- a missing-database negative `amrfinder` path that exits nonzero and produces
  no success report.

Packaging validation records:

- built-wrapper metadata/help/compile, literal-quoting, default and explicit
  command dispatch, complete task examples, output-file and negative-path runs:
  executed on the final `4.2.22-r1` wrapper and recorded in the task evidence;
- declared native platforms and platform/backend coupling: native `linux/amd64`
  Docker, Podman and Apptainer validation on `xjp`; arm64 hosts use
  Docker/Podman emulation only;
- Docker/Podman/Apptainer direct smoke status: manifest exact commands are run
  fresh and offline on each backend, with Docker/Podman read-only root and
  non-root checks and an actual read-only Apptainer SIF;
- actual host bind and read-only database path evidence: separate wrapper runs
  for all three backends;
- approved current-release backend exception: none.

Direct container smoke is fast and offline; it does not replace validation of
specialized database releases or real study datasets.

</details>

## Troubleshooting

- `No valid AMRFinder database is found` or a missing `AMRProt.fa.phr` message:
  prepare a database with `amrfinder_update --database` into a writable root
  and pass `--database <root>/latest`; check that the path exists inside the
  container backend.
- `amrfinder_update` fails on a read-only path: the default `/opt/amrfinderplus/data`
  path and read-only SIF roots are not writable; pass a host-visible writable
  root with `--database` (and bind it for backends that do not mount it).
- Database files are replaced or missing after an interrupted update: inspect
  the target version directory and re-run with a fresh root or use
  `--force_update` only when overwriting is intended.
- Missing files or paths with spaces: use mounted paths visible inside the
  container and quote paths in the wrapping shell; the upstream commands also
  accept gzip-compressed FASTA/GFF input where documented.
- An `amrfinder` input FASTA path containing an apostrophe (`'`) fails in
  AMRFinderPlus 4.2.22 with `Cannot open file ... to get file size`; see
  "Known upstream issue" above. Use a path without apostrophes and verify the
  exit status before reuse. Output paths and `--name` text accept spaces and
  apostrophes when properly quoted.
- StxTyper offline fixture check fails: verify the container installed the
  upstream `stx/` data and that temporary output paths are writable; no network
  access is needed for the bundled fixture.

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: Public Domain / United States Government Work.

The TAFFISH app packaging code and documentation are licensed under
Apache-2.0. The upstream AMRFinderPlus software and database are United States
Government Work / public domain material under their upstream notices. The
upstream license and citation files are retained in the image at:

```text
/usr/local/share/licenses/amrfinderplus/LICENSE
/usr/local/share/licenses/amrfinderplus/CITATION.md
```

When reporting results, cite AMRFinderPlus and state both software and database
versions. Upstream recommends `amrfinder -V` for complete software/database
version reporting once a database is available.

Primary citation: Feldgarden M, Brover V, Gonzalez-Escalona N, Frye JG,
Haendiges J, Haft DH, Hoffmann M, Pettengill JB, Prasad AB, Tillman GE,
Tyson GH, Klimke W. 2021. AMRFinderPlus and the Reference Gene Catalog
facilitate examination of the genomic links among antimicrobial resistance,
stress response, and virulence. Scientific Reports 11:12728.
doi: `10.1038/s41598-021-91456-0`. PMID: `34135355`.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
