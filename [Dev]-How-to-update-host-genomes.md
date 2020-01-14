## Index file generation
- The process starts with a FASTA file (extension `.fa` / `.fna` / `.fasta`). A user may provide it or you may need to download it from GenBank / RefSeq.
- Upload the file to `s3://idseq-database/host_filter/carp/2019-04-17/` or similar depending on the name of your host genome and the date you're generating it.
- Copy `ERCC.fasta` and `ERCC.gtf` from `s3://idseq-database/host_filter/ercc/<most-recent-timestamp>/` folder to your host_filter folder (e.g. `s3://idseq-database/host_filter/carp/2019-04-17/`)
- Use [host_genome.json](https://github.com/chanzuckerberg/idseq-dag/blob/master/examples/host_genome.json) as a template, change the relevant paths and run `idseq_dag --no-versioned-output host_genome.json` to generate new host genome index files.
- The index files such as `*_STAR_genome.tar` will be put in a dir named by the version of the pipeline. Move all the files from that dir into its parent dir. 
- Remember to include a README file detailing the generation source information in the same directory.

## How to retrieve files from NCBI
This is only necessary if you're given an accession like `GCF_000325575.1`:
- Go to NCBI and search for the accession: https://www.ncbi.nlm.nih.gov/assembly/
- In the right sidebar, click "Download the RefSeq/GenBank assembly". Use the RefSeq one if available because it may be de-duped/curated (https://www.ncbi.nlm.nih.gov/books/NBK50679/#RefSeqFAQ.what_is_the_difference_between_1).
- Download the file that ends in `_genomic.fna.gz` or similar and that's your FASTA file.
- If there are multiple files such as `cds_from_genomic.fna.gz` or `rna_from_genomic.fna.gz`, pick the largest one that ends in only `_genomic.fna.gz`.
- You should unpack the fasta file and rename the extension from .fna to .fa (same format).

## Web app update
- The web app then needs to be informed of the presence of a new host genome and the location of its index files. You could go to [idseq.net/host_genomes](https://idseq.net/host_genomes) and add your new host_genome record to the db from there through the web interface. However, it would be better to add it through a migration and thereby document it as code, like this [template](https://github.com/chanzuckerberg/idseq-web/blob/master/app/lib/add_host_genome_migration_example.rb).
- If you're just updating an existing HostGenome: write a migration that does something like HostGenome.find_by_name("Mouse") and updates s3_star_index_path and s3_bowtie2_index_path to the new paths.
- When a new HostGenome is created, default metadata fields will be added automatically. After you've added the new host_genome in your local dev environment, do `HostGenome.find_by(name: "{YOUR_HOST_GENOME_NAME}").metadata_fields.pluck(:name)` and verify that metadata fields were added correctly. If you get an empty [], it may be because your local db does not have the field flags set. Try `MetadataField.all.where(default_for_new_host_genome: true)`. You should get a bunch of fields returned. 
- (Uncommon) Remove any metadata fields such as "host_age", "diseases_and_conditions", or "host_sex" that don't make sense for your host. Add those changes to your migration code.
- (Uncommon) If your host is an insect or human, update the taxa_category in host_genomes so that only appropriate sample types will be suggested for it.
- Verify things are working!

## Verification steps
- Start on local dev or staging first and do some test runs.
- Go to samples/upload. Pick a project and upload some test input files.
- In step 2 (Upload Metadata), verify that your Host Genome can be selected from the dropdown.
- When your Host Genome is selected, verify that input fields show up for the required metadata fields. This confirms that metadata fields were properly added to your host genome.
- Verify that your sample run completes successfully. If possible, verify that your new host_genome actually filters out reads from that organism by using an input with known ground truth. You can generate a synthetic input file using [idseq-bench](https://github.com/chanzuckerberg/idseq-bench).

## Debugging
- Issue: `EXITING because of FATAL PARAMETER ERROR: limitGenomeGenerateRAM=50000000000 is too small for your genome. SOLUTION: please specify --limitGenomeGenerateRAM not less than 80391552384 and make that much RAM available`.
- Solution: Hardcode `--limitGenomeGenerateRAM 80391552384` in `idseq_pipeline/commands/host_indexing_functions#make_star_index` locally and run again.

- Issue: Host generation is taking several hours before even reaching `start making STAR index`.
- Solution: You may be stuck at the split_fasta step (add debug log lines to pinpoint the hang). In Python3 with self assembled fasta files, you may run into a string encoding issue (e.g. a comparison `line[0] == '>'` will fail with the wrong encoding). Try changing all the `open` lines in split_fasta to UTF-8 instead of bytes like `open(m8_file, 'r', encoding='utf-8')`.

- Issue: `subprocess.CalledProcessError: Command [STAR command] returned non-zero exit status 104.`
- Solution: This is likely the RAM issue above. Run the command separately to verify, ex: `STAR --runThreadN 32 --runMode genomeGenerate ...` and then hardcode the recommended RAM limit in your code.

## [DEPRECATED] Index file generation -- THE OLD WAY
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