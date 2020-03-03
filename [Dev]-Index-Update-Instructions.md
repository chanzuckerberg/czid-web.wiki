## Overview
  IDseq uses the curated NCBI datasets to build indexes and lookup tables to enable metagenomic analysis as part of the IDseq pipeline. The following datasets are downloaded periodically from NCBI and a one-click index generation process is setup for periodical reference database updates.
   * [**nt.gz**](https://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/nt.gz): (NCBI curated nucleotide database): we use [gsnap](http://research-pub.gene.com/gmap/) to build/search the index from nt.
   * [**nr.gz**](https://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/nr.gz): (NCBI curated protein database): we use [rapsearch2](http://omics.informatics.indiana.edu/mg/RAPSearch2/) to build/search the index from nr.
   * [**accession2taxid**](https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/accession2taxid): accession(sequence identifier as shown in nt/nr) to taxon id mapping. We build the mapping into a berkeley db table through python shelve.
   * [**taxdump.tar.gz**](https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/taxdump.tar.gz): taxonomy information including the whole NCBI taxonomy information. We build the taxon to lineage mapping into a berkeley db table similar to above.

  The files above are copied automatically by the process [described here](https://github.com/chanzuckerberg/idseq-web/wiki/%5BDev%5D-Index-Update-Instructions#copy-required-data-from-ncbi-to-s3). 

  [View current indexing ec2 instances in auto-scaling groups](https://us-west-2.console.aws.amazon.com/ec2/autoscaling/home?region=us-west-2#AutoScalingGroups:filter=index-;view=instances)

  The next section details the index update process.

## Important Update

- As of this writing, we have switched back to using Berkeley DB instead of SQLite.
- `2020-02-16`: Ensure that in `alignment_data` **you have LZ4 versions of NR and NT** (`nr.lz4` and `nt.lz4`) to checksum against reference download corruption. Otherwise, there will be unpredictable and hard to debug errors.

## Step by Step Guide for Index Update (IDseq Internal)

  1. Make sure you have access to [idseq-infra](https://github.com/chanzuckerberg/idseq-infra) and the right AWS credentials for the idseq account
  2. Find the latest ncbi download datestamp `<DATESTAMP>` by looking at `aws s3 ls s3://idseq-database/ncbi-sources/`
  3. Kickoff the indexing jobs (one-click index generation): go to the [submit_idseq_update_jobs](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/functions/submit_idseq_update_jobs?tab=graph) lambda function. Configure a test event with ``` {"NcbiDate": "<DATESTAMP>" } ``` and click the **Test** button to start the index building. It takes about two days for the index to be generated. The gsnap indexing is typically the slowest. The presence of `s3://idseq-database/alignment_indexes/<DATESTAMP>/nt_k16.tar` typically indicates that the index is done generating.  But to be sure. Please read through the components sections below to make sure all the data is generated. NOTE: if there is an error in a update job and execution halts, you will need to manually terminate the job's ec2 instance to run it again. Monitor the running jobs by tailing the local machine log. For example: `ssh ec2-user@10.131.102.49` and `tail -f /var/log/cloud-init-output.log`.
`
  4. Deploying the index to the staging tier
     
     * Run update_lineage_db on idseq-web: `bin/shell staging " NCBI_DATE=<DATESTAMP> rake update_lineage_db"`. This can take more than an hour.  

     * Run create_alignment_config on idseq-web: `bin/shell staging " NCBI_DATE=<DATESTAMP> rake create_alignment_config"`. This should be take less than a minute. 

     * Update phage list: follow instructions in [taxon_lineage_helper.json](https://github.com/chanzuckerberg/idseq-web/blob/master/app/helpers/taxon_lineage_helper.rb)
     * Update default alignment index update on terraform to enable the new index. Please make sure there are no pipeline jobs running in the tier.
       * `git clone git@github.com:chanzuckerberg/idseq-infra.git; cd idseq-infra`
       * change the alignment_index_date var in fogg.yml to <DATESTAMP> and then run `fogg apply`
       * Go to terraform/envs/staging/{gsnap|rapsearch|web} and run `make apply` under each directory respectively
       * Redeploy to staging so that the env vars refresh from Chamber
       * Submit a sample to the staging tier and make sure everything works fine
       * Verify that the new alignment config is in effect with `PipelineRun.last.alignment_config.name`
     * Try a variety of samples to test performance
     * Submit a PR to update `ALIGNMENT_CONFIG_DEFAULT_NAME` in `docker-compose.yml` for local dev submissions.
  5. Terminate all current ec2 instances running in rapsearch or gsnap autoscaling groups, so that new ones will spawn and grab the updated NCBI indexes
  6. Deploying the index to the prod tier: same as 4 except `s/staging/prod/`
  7. After deploying to prod, consider bumping the idseq-dag pipeline version to facilitate reruns.


## Components

### Copy Required Data from NCBI to S3

  * Copy script on [github](https://github.com/chanzuckerberg/idseq-copy-tool)
  * The script will run twice a month through the [submit_ncbi_copy_job](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/functions/submit_ncbi_copy_job?tab=graph) lambda function and be stored under `s3://idseq-database/ncbi-sources/<DATESTAMP>`
  * The list of files downloaded are listed in the Overview section
  * This should be scheduled to run periodically with a [cloudwatch rule](https://us-west-2.console.aws.amazon.com/cloudwatch/home?region=us-west-2#rules:name=ncbi_copy_1st_15th)

### Build Index from  NT

  * This should execute in 24 to 72 hours (took ~51 hrs in Feb 2020).
  * The index is built with gsnap on **nt** through [a cloud_init script](https://github.com/chanzuckerberg/idseq-infra/blob/master/terraform/envs/staging/index-gsnap/templates/cloud_init.sh.tpl). It could be kicked off as part of the [submit_idseq_update_jobs](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/functions/submit_idseq_update_jobs?tab=graph) lambda function mentioned above.
  * `s3://idseq-database/alignment_indexes/<DATESTAMP>/nt_k16.tar` should be generated from this step.

### Build Index from  NR

  * This should execute in less than 24 hours
  * The index is built with rapsearch2 on **nr** through [a cloud_init script](https://github.com/chanzuckerberg/idseq-infra/blob/master/terraform/envs/staging/index-rapsearch/templates/cloud_init.sh.tpl). It could be kicked off as part of the [submit_idseq_update_jobs](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/functions/submit_idseq_update_jobs?tab=graph) lambda function mentioned above.
  * `s3://idseq-database/alignment_indexes/<DATESTAMP>/nr_rapsearch[.info]` should be generated from this step.
  * The log file of the cloud init script run should also be copied over: ``s3://idseq-database/alignment_indexes/<DATESTAMP>/NR_cloud-init-output.log``


### Build accession2taxid Lookup  Table and nt/nr Lookup Table

  * This should execute in less than 24 hours
  * The accession2taxid lookup table is generated on all the accession2taxid files under `s3://idseq-database/ncbi-sources/<DATESTAMP>/accession2taxid/` through  [a cloud_init script](https://github.com/chanzuckerberg/idseq-infra/blob/master/terraform/envs/staging/index-accessions/templates/cloud_init.sh.tpl). It could be kicked off as part of the [submit_idseq_update_jobs](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/functions/submit_idseq_update_jobs?tab=graph) lambda function mentioned above.
  * A number of critical files will be generated through this step including
    * `s3://idseq-database/alignment_data/<DATESTAMP>/accession2taxid.db`: accession to taxid lookup table
    * `s3://idseq-database/alignment_data/<DATESTAMP>/taxid2wgs_accession.db`: taxon to list of whole genome accessions
    * `s3://idseq-database/alignment_data/<DATESTAMP>/nr_loc.db`: accession to seqeunce location info in nr
    * `s3://idseq-database/alignment_data/<DATESTAMP>/nt_loc.db`: accession to seqeunce location info in nt
  * The log file of the cloud init script run should also be copied over: `s3://idseq-database/alignment_data/<DATESTAMP>/ACCESSIONS_cloud-init-output.log`
  

### Build Taxonomy and Lineage Database

  * This should execute in less than 24 hours (less than 1 hr in Feb 2020).
  * The index is built with gsnap on taxdump.tar.gz  through [a cloud_init script](https://github.com/chanzuckerberg/idseq-infra/blob/master/terraform/envs/staging/index-lineages/templates/cloud_init.sh.tpl). It could be kicked off as part of the [submit_idseq_update_jobs](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/functions/submit_idseq_update_jobs?tab=graph) lambda function mentioned above.
  * A number of critical files will be generated including
    * `s3://idseq-database/taxonomy/<DATESTAMP>/taxid-lineages.db`: taxon to lineage lookup table
    * `s3://idseq-database/taxonomy/<DATESTAMP>/deuterostome_taxids.txt`: deuterostome list
    * `s3://idseq-database/taxonomy/<DATESTAMP>/taxid-lineages.csv.gz`: lineage csv used for idseq-web taxon_lineage table
  * The log file of the cloud init script run should also be copied over: `s3://idseq-database/taxonomy/<DATESTAMP>/LINEAGE_cloud-init-output.log`

### Self-termination mechanisms

  The [submit_idseq_update_jobs](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/functions/submit_idseq_update_jobs?tab=graph) lambda function mentioned above will kick off indexing jobs through a cloud init script but it doesn't have a way to terminate the instance once the index is generated. We therefore setup a **cleanup** lambda function [cleanup_index_asg](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/functions/cleanup_index_asg?tab=graph) that runs once an hour to scale down instances who are finished with its indexing step.

## Benchmarking

  `Coming soon`
