## Index file generation
- See https://github.com/chanzuckerberg/idseq-pipeline/blob/master/idseq_pipeline/cli.py  Run `idseq_pipeline host_indexing` command with the input fasta file. 
- Example command: `INPUT_FASTA_S3=s3://idseq-database/host_filter/cat/2018-12-04-utc-1543964501-unixtime__2018-12-04-utc-1543964501-unixtime/GCA_000003115.1_catChrV17e_genomic.fa OUTPUT_PATH_S3=s3://idseq-database/host_filter/cat/2018-12-04-utc-1543964501-unixtime__2018-12-04-utc-1543964501-unixtime HOST_NAME=cat idseq_pipeline host_indexing`
- Use the same datetime format (just set them both to the same datetime even though it represents 'source file time'__'generation time'). It'll upload STAR_genome.tar and bowtie2_genome.tar to the output path.
- My recommendation is to run on the dagtest machine or a similar dev machine and monitor the execution with something like `screen`.
- Example error: `EXITING because of FATAL PARAMETER ERROR: limitGenomeGenerateRAM=50000000000is too small for your genome. SOLUTION: please specify --limitGenomeGenerateRAM not less than 80391552384 and make that much RAM available`.
- Solution: Hardcode `--limitGenomeGenerateRAM 80391552384` in `idseq_pipeline/commands/host_indexing_functions#make_star_index` locally and run again.

## Usage update
- Do something like HostGenome.find_by_name("Mouse") and update s3_star_index_path and s3_bowtie2_index_path to the new paths.
- For new HostGenomes you should probably put it into a migration file and will also need to set default_background_id and sample_memory (60000 by default).
- Start on staging first and do some test runs.
- Verify things are working!