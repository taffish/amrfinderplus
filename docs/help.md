taf-amrfinderplus 4.2.7-r1

Purpose:
  NCBI AMRFinderPlus runtime for detecting antimicrobial resistance genes,
  resistance-associated point mutations, and selected virulence/stress genes
  from bacterial protein and/or assembled nucleotide sequences.

Usage:
  taf-amrfinderplus -- --help
  taf-amrfinderplus -- --version
  taf-amrfinderplus -- -p proteins.faa --database DB/latest > amrfinder.tsv
  taf-amrfinderplus amrfinder_update --database DBROOT/data
  taf-amrfinderplus amrfinder_index DBROOT/data/YYYY-MM-DD.N

Common workflows:
  taf-amrfinderplus amrfinder_update --database "$PWD/amr-db/data"
  taf-amrfinderplus -- -p proteins.faa --database "$PWD/amr-db/data/latest"
  taf-amrfinderplus -- -n contigs.fa -O Escherichia --plus --database "$PWD/amr-db/data/latest"
  taf-amrfinderplus -- -p proteins.faa -g annotation.gff -n contigs.fa -O Escherichia --plus --database "$PWD/amr-db/data/latest"

Packaged commands:
  amrfinder           Default AMRFinderPlus command.
  amrfinder_update    Download and index an AMRFinderPlus database.
  amrfinder_index     Rebuild BLAST/HMMER indices for a database directory.
  stxtyper            Stx operon typing helper.
  blastn/blastp       BLAST+ runtime dependencies.
  hmmsearch/hmmscan   HMMER runtime dependencies.

Upstream help and version:
  taf-amrfinderplus -- --help
  taf-amrfinderplus -- --version
  taf-amrfinderplus amrfinder --help
  taf-amrfinderplus amrfinder_update --help
  taf-amrfinderplus amrfinder_index --help

Inputs:
  -p, --protein FILE       Protein FASTA.
  -n, --nucleotide FILE    Assembled nucleotide FASTA.
  -g, --gff FILE           Annotation GFF for combined protein/nucleotide runs.

Key outputs:
  stdout                   Tab-delimited AMRFinderPlus report.
  --protein_output FILE    FASTA of detected protein regions.
  --nucleotide_output FILE FASTA of detected nucleotide regions.
  --mutation_all FILE      All screened point-mutation positions.

Database setup:
  AMRFinderPlus databases are not bundled in the image. Prepare one explicitly:

    mkdir -p ~/.local/share/taffish/databases/amrfinderplus
    cd ~/.local/share/taffish/databases/amrfinderplus
    taf-amrfinderplus amrfinder_update --database "$PWD/data"

  Then run with:

    taf-amrfinderplus -- -p proteins.faa --database "$PWD/data/latest"

Platform and resources:
  Native image platform is linux/amd64. Docker/Podman on arm64 hosts use
  amd64 emulation through the app wrapper. Thread count is controlled by
  AMRFinderPlus --threads.

Boundaries:
  The image fixes AMRFinderPlus software 4.2.7 but not a moving production
  database. Methods should report both software and database versions.
  Smoke tests are offline and do not download a production database.
  AMRFinderPlus reports gene/mutation presence, not phenotypic resistance.

Detailed documentation:
  https://github.com/ncbi/amr/wiki
  https://www.ncbi.nlm.nih.gov/pathogens/antimicrobial-resistance/AMRFinder/

Wrapper options:
  taf-amrfinderplus --help       Show this TAFFISH help.
  taf-amrfinderplus --version    Show TAFFISH wrapper version.
  taf-amrfinderplus --compile    Compile the TAFFISH wrapper.
  taf-amrfinderplus -- --help    Pass option-leading arguments to amrfinder.
