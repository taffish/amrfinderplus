taf-amrfinderplus 4.2.22-r1

Purpose:
  Run NCBI AMRFinderPlus 4.2.22 to match protein or assembled nucleotide
  sequences against a user-managed database and write a tab-delimited report
  of reference gene and point-mutation matches.

Usage:
  taf-amrfinderplus --help
  taf-amrfinderplus --version
  taf-amrfinderplus --compile
  taf-amrfinderplus -- --help
  taf-amrfinderplus -- --version
  taf-amrfinderplus -- -p proteins.faa --database DB/latest > report.tsv
  taf-amrfinderplus -- -n contigs.fa --database DB/latest > report.tsv
  taf-amrfinderplus -- -p proteins.faa -g annotation.gff -n contigs.fa --database DB/latest > report.tsv
  taf-amrfinderplus amrfinder_update --database DBROOT/data
  taf-amrfinderplus amrfinder_index DBROOT/data/YYYY-MM-DD.N
  taf-amrfinderplus stxtyper -n genome.fa > stx.tsv
Common workflows:
  taf-amrfinderplus -- -p proteins.faa --database "$PWD/amr-db/data/latest"
  taf-amrfinderplus -- -n contigs.fa -O Escherichia --plus --database "$PWD/amr-db/data/latest"
  taf-amrfinderplus -- -p proteins.faa -g annotation.gff -n contigs.fa -O Escherichia --plus --database "$PWD/amr-db/data/latest"
  taf-amrfinderplus -- -n contigs.fa -O Escherichia --mutation_all mutations.tsv --database "$PWD/amr-db/data/latest"
  taf-amrfinderplus -- -p proteins.faa --plus --output report.tsv --protein_output hits.faa --database "$PWD/amr-db/data/latest"
  taf-amrfinderplus -- --list_organisms --database "$PWD/amr-db/data/latest"
Packaged commands:
  amrfinder           Default search and report command.
  amrfinder_update    Download and index a database into a writable root.
  amrfinder_index     Rebuild BLAST/HMMER indices for a database directory.
  stxtyper            Stx operon typing helper.
  Runtime tools       BLAST+, HMMER and upstream helpers are available in command mode.
Command help and versions:
  taf-amrfinderplus amrfinder --help
  taf-amrfinderplus amrfinder_update --help
  taf-amrfinderplus amrfinder_index --help
  taf-amrfinderplus stxtyper --help
  taf-amrfinderplus blastn -version
  taf-amrfinderplus hmmsearch -h

Inputs and key options:
  -p, --protein FILE       Protein FASTA (gzip accepted).
  -n, --nucleotide FILE    Assembled nucleotide FASTA (gzip accepted).
  -g, --gff FILE           GFF locations for protein features in the nucleotide input.
  -O, --organism NAME      Select a taxonomy group; list names with --list_organisms.
  -d, --database DIR       Database directory or root/latest link (default: $AMRFINDER_DB).
  --plus                   Include additional database categories in the report.
  --mutation_all FILE      Write all screened point-mutation rows to FILE.
  -o, --output FILE        Write the report to FILE instead of stdout.
  --name NAME              Add a fixed first column to report rows.
  --threads N              Set the maximum thread count (default: 4).

Key outputs:
  stdout                   Tab-delimited report; columns depend on inputs, options and database version.
  --output FILE            Report written to a named file instead of stdout.
  --protein_output FILE    FASTA of reported protein regions.
  --nucleotide_output FILE FASTA of reported nucleotide regions.
  --mutation_all FILE      All screened point-mutation positions for the selected organism.

Database setup:
  AMRFinderPlus databases are not bundled. Prepare one with the installed wrapper:
    mkdir -p ~/.local/share/taffish/databases/amrfinderplus
    cd ~/.local/share/taffish/databases/amrfinderplus
    taf-amrfinderplus amrfinder_update --database "$PWD/data"
  Then run with:
    taf-amrfinderplus -- -p proteins.faa --database "$PWD/data/latest"
  For a database outside the working directory or home, bind it read-only:
    TAFFISH_DOCKER_RUN_ARGS="-v /data/amr-db:/amr-db:ro" TAFFISH_CONTAINER_BACKEND=docker taf-amrfinderplus -- -p proteins.faa --database /amr-db/latest
    TAFFISH_PODMAN_RUN_ARGS="-v /data/amr-db:/amr-db:ro" TAFFISH_CONTAINER_BACKEND=podman taf-amrfinderplus -- -p proteins.faa --database /amr-db/latest
    TAFFISH_APPTAINER_RUN_ARGS="--bind /data/amr-db:/amr-db:ro" TAFFISH_CONTAINER_BACKEND=apptainer taf-amrfinderplus -- -p proteins.faa --database /amr-db/latest

Platform and boundaries:
  Native image platform is linux/amd64. Docker, Podman and Apptainer are validated
  on native linux/amd64; arm64 hosts use Docker/Podman amd64 emulation. The image
  fixes software 4.2.22 but not a moving database; report both versions. Smoke
  tests are offline. amrfinder_update needs network access and a writable root.
  The app reports reference matches and does not infer phenotypes.
Known upstream issue: an amrfinder input FASTA path containing an apostrophe (')
  can fail with "Cannot open file ... to get file size"; use a path without
  apostrophes. Output paths and --name values accept apostrophes when shell-quoted.

Detailed documentation:
  https://github.com/ncbi/amr/wiki
  https://www.ncbi.nlm.nih.gov/pathogens/antimicrobial-resistance/AMRFinder/

Wrapper options:
  taf-amrfinderplus --help       Show this TAFFISH help.
  taf-amrfinderplus --version    Show TAFFISH wrapper version.
  taf-amrfinderplus --compile    Print the generated wrapper shell (optional arguments are rendered).
  taf-amrfinderplus -- --help    Pass option-leading arguments to amrfinder.
