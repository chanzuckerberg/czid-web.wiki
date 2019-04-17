## Index file generation
- You'll most likely be given a `.fa` or `.fna` file. If you get an `.fna` file, you can safely rename it to `.fa`.
- Upload the file to `s3://idseq-database/host_filter/cat/2018-12-04-utc-1543964501-unixtime__2018-12-04-utc-1543964501-unixtime/`. 
    - The datetime format is ('source file time'__'generation time'). You can set them both to the same datetime if you're not sure.
    - Also use the appropriate host name (i.e. `cat`)
- You'll need to run `idseq_pipeline host_indexing` command with the input fasta file. See https://github.com/chanzuckerberg/idseq-pipeline/blob/master/idseq_pipeline/cli.py
    - Example command: `INPUT_FASTA_S3=s3://idseq-database/host_filter/cat/2018-12-04-utc-1543964501-unixtime__2018-12-04-utc-1543964501-unixtime/GCA_000003115.1_catChrV17e_genomic.fa INPUT_GTF_S3=s3://idseq-database/host_filter/cat/2018-12-04-utc-1543964501-unixtime__2018-12-04-utc-1543964501-unixtime/ERCC.gtf OUTPUT_PATH_S3=s3://idseq-database/host_filter/cat/2018-12-04-utc-1543964501-unixtime__2018-12-04-utc-1543964501-unixtime HOST_NAME=cat idseq_pipeline host_indexing`
- It'll upload STAR_genome.tar and bowtie2_genome.tar to the output path. Can take a few minutes to an hour.
- My recommendation is to run on the dagtest machine (`idseq-staging-dagtest`, a powerful sandbox machine meant for stuff like this) or a similar dev machine and monitor the execution with something like `screen`.
- In cases where you get a .fa and .gtf file, you want to append the ERCC equivalent to both. So go to s3://idseq-database/host_filter/ercc/{current}, and generate 2 new files like genome_with_ercc.fa and genome_with_ercc.gtf. You can do something like `cat file1 file2 > new_file`.
- In cases where you get a GFF file, convert to GTF by installing gffread and running `gffread my.gff3 -T -o my.gtf` (http://ccb.jhu.edu/software/stringtie/gff.shtml).
- The GTF/ERCC files are needed so that STAR will map the ERCCs and host genes in the pipeline.

#### Debugging
- Example error: `EXITING because of FATAL PARAMETER ERROR: limitGenomeGenerateRAM=50000000000is too small for your genome. SOLUTION: please specify --limitGenomeGenerateRAM not less than 80391552384 and make that much RAM available`.
- Solution: Hardcode `--limitGenomeGenerateRAM 80391552384` in `idseq_pipeline/commands/host_indexing_functions#make_star_index` locally and run again.

## Web app update
- For new HostGenomes: make a migration that adds a new HostGenome record. Template here: https://github.com/chanzuckerberg/idseq-web/pull/2157
- For existing HostGenomes that you are just updating: write a migration that does something like HostGenome.find_by_name("Mouse") and updates s3_star_index_path and s3_bowtie2_index_path to the new paths.
- Start on local dev or staging first and do some test runs.
- When a new HostGenome is created, default metadata fields will be added automatically. Do `HostGenome.find_by(name: "{YOUR_HOST_GENOME_NAME}").metadata_fields.pluck(:name)` and verify that metadata fields were added correctly.
  - (Uncommon) Remove any metadata fields such as "host_age", "diseases_and_conditions", or "host_sex" that don't make sense for your host.
- Verify things are working!

## Verification steps
- Go to samples/upload. Pick a project and upload some test input files.
- In step 2 (Upload Metadata), verify that your Host Genome can be selected from the dropdown.
- When your Host Genome is selected, verify that input fields show up for the required metadata fields. This confirms that metadata fields were properly added to your host genome.
