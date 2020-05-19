## Background
  IDseq uses public NCBI datasets to build indexes and lookup tables for metagenomic analysis. The following datasets are downloaded periodically from NCBI for index generation.
   * [**nt.gz**](https://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/nt.gz): (NCBI curated nucleotide database): we use [gsnap](http://research-pub.gene.com/gmap/) to build/search the index from nt.
   * [**nr.gz**](https://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/nr.gz): (NCBI curated protein database): we use [rapsearch2](http://omics.informatics.indiana.edu/mg/RAPSearch2/) to build/search the index from nr.
   * [**accession2taxid**](https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/accession2taxid): accession (sequence identifier as shown in nt/nr) to taxon ID mapping. We build the mapping into a berkeley db table through python shelve.
   * [**taxdump.tar.gz**](https://ftp.ncbi.nlm.nih.gov/pub/taxonomy/taxdump.tar.gz): taxonomy information including the whole NCBI taxonomy. We build the taxon to lineage mapping into a berkeley db table similar to above.

  The next section details the index generation process.

## Debugging Guide for Index Generation (IDseq Internal)

  Index generation is fully automated as of 2020-05 in an [AWS state machine](https://us-west-2.console.aws.amazon.com/states/home?region=us-west-2#/statemachines/view/arn:aws:states:us-west-2:732052188396:stateMachine:idseq-prod-index-generation-state-machine).

  _Note:_ As of this writing, success and failure alerts are sent to IDseq internal Slack.

  _Note:_ It typically takes about three days for all index files to be generated so be patient. The gsnap indexing is typically the slowest. See progress in [cloudwatch](https://us-west-2.console.aws.amazon.com/cloudwatch/home?region=us-west-2#logStream:group=/aws/batch/job;prefix=idseq-prod-index-generation-gsnap;streamFilter=typeLogStreamPrefix).

  1. Make sure you have access to the [idseq](https://github.com/chanzuckerberg/idseq) monorepo and the right AWS credentials for the idseq account.

  2. Check the latest set of NCBI downloads by running `aws s3 ls s3://idseq-database/ncbi-sources/`. The successful completion of a set of downloads is signaled by a `done` file. For example, `s3://idseq-database/ncbi-sources/2020-04-16/done`. Notes:

  * Both dev and prod state machines copy to this dir
  * The [copy script](https://github.com/chanzuckerberg/idseq/blob/master/workflows/docker-index-generation/download_index_sources.py) will skip copying if an appropriate done file is detected.

  3. Check that the [cloudwatch event rule](https://us-west-2.console.aws.amazon.com/cloudwatch/home?region=us-west-2#rules:name=every_lunar_month) is enabled and targeting the state machine. Currently this is `every_lunar_month` and `idseq-prod-index-generation-state-machine`.

  4. Check that index generation [state machine](https://us-west-2.console.aws.amazon.com/states/home?region=us-west-2#/statemachines/view/arn:aws:states:us-west-2:732052188396:stateMachine:idseq-prod-index-generation-state-machine) executed successfully. Find any `TaskFailed` in the `Execution event history`. Copy the `LogStreamName` for step 5.

  5. Open the log of the failed task in Cloudwatch. For a batch job task, try searching by the prefix [`idseq-prod-index`](https://us-west-2.console.aws.amazon.com/cloudwatch/home?region=us-west-2#logStream:group=/aws/batch/job;prefix=idseq-prod-index;streamFilter=typeLogStreamPrefix) . _Note:_ Our Slack alerts are configured to link to the appropriate log directly.

  6. Try to identify the root cause of the failure from the log. _Note:_ the index generation shell scripts are configured to exit on the first failure and to print each command before exiting it (`set -xe`). They are also configured to exit if any part of a piped command errors (`pipefail`).

  7. Check the `*_stats.txt` file in each output dir for data quality issues. As a final command, each `generate-index-*.sh` script runs [compare_index_files.py](https://github.com/chanzuckerberg/idseq/blob/master/workflows/docker-index-generation/compare_index_files.py) to get stats on its outputs. The stats are stored in a text file in each output dir. You can read them with a command such as `aws s3 cp s3://idseq-database/alignment_data/2020-02-10/alignment_data_files_stats.txt - | less`. The output should look like:
```
  FILENAME                                      2020-02-10      2020-02-03          % DIFF
  accession2taxid.db                                 64 GB           64 GB            0.0%
  accession2taxid.db.lz4                              4 GB            3 GB            4.7%
  accession2taxid.gz                                  2 GB            2 GB            2.7%
  accession2taxid_wgs.gz                            483 KB          468 KB            3.1%
  ...
```
  
  8. Re-run any batch job as needed to avoid the cost of re-running the whole state machine. Create a [new batch job](https://us-west-2.console.aws.amazon.com/batch/home?region=us-west-2#/jobs/new) and fill in the appropriate job queue and job definition. They should all start with `idseq-prod-index-generation`. You can get the values from `Step Details` of the state machine. 

## Step by Step Guide for Index Deployment (IDseq Internal)

  Unlike generation, deployment is still a manual process.

  1. Add the latest NCBI date generated by the process above to the [list of index names in the idseq monorepo](https://github.com/chanzuckerberg/idseq/blob/master/workflows/terraform/alignment.tf) for **both** gsnap and rapsearch2. If there are two NCBI dates in the list of index names already, remove the oldest when you add yours. By having two active dates, runs with the previous configuration can finish uninterrupted. The date for new runs is set in idseq-web, as described below.

  2. Follow the normal instructions in the idseq repo to deploy. At time of writing, that means navigating to the `workflows` directory.
  * For `dev`, run `source environment`
  * For staging, run `source environment.staging`
  * For prod, run `source environment.prod`

  Then run `make deploy`. Agree to the confirmation prompt. Soon that step may be automated, so please read the idseq repo docs. Be sure to deploy to all three environments!

  3. Deploy the index to the staging tier

     * `<DATESTAMP>` is the NCBI date of the latest generated files as above

     * Run `update_lineage_db` script on idseq-web: `bin/shell staging "NCBI_DATE=<DATESTAMP> rake update_lineage_db"`. This should take less than 20 min. It will load new lineage info into idseq-web and remove outdated info. The new info won't be used until you run the next step. All the lineage info is versioned. _NOTE:_ You can run this step locally first if you like.
       * You may run into an error that says `Only in new_ids`. This is likely caused by taxa that have no rank, which we don't want in IDseq anyway. Double check on NCBI. For example: 
[Pasteurella](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?mode=Info&id=745). Then you can run with `noverify` option.

     * Run `create_alignment_config` script on idseq-web: `bin/shell staging " NCBI_DATE=<DATESTAMP> rake create_alignment_config"`. This should be take less than a minute. It sets the index date to use for new runs, and it will validate that all the files expected index files exist in s3. _NOTE:_ You can run this step locally first if you like.

     * Update phage list: follow instructions in [taxon_lineage_helper.json](https://github.com/chanzuckerberg/idseq-web/blob/master/app/helpers/taxon_lineage_helper.rb)

     * Update [default config in AWS](https://us-west-2.console.aws.amazon.com/systems-manager/parameters/?region=us-west-2#list_parameter_filters=Name:Contains:ALIGNMENT_CONFIG_DEFAULT_NAME) and [restart ECS web task](https://us-west-2.console.aws.amazon.com/ecs/home?region=us-west-2#/clusters/staging/services/idseq-staging-web/tasks) or re-deploy idseq-web.

     * Run a variety of samples to sanity check accuracy and performance. Choose samples that you can compare before and after. _Note:_ there is some random noise in results on the same inputs. The pipeline is not purely deterministic.

  4.  Deploy the index to prod tier: Same as 3) except `s/staging/prod/`.

  5.  After deploying to prod, bump the idseq-dag pipeline version to facilitate reruns and avoid any caching issues. See for example https://github.com/chanzuckerberg/idseq-dag/pull/249 .

  6. Deploy the index to sandbox tier: Same as 3) except `s/staging/sandbox/`. This is necessary because sandbox is where new developers populate their local database from during initial setup, and having the correct AlignmentConfig is crucial for being able to run samples in the local environment.


## Components

### State Machine

  * The components below are all controlled in an [AWS state machine](https://us-west-2.console.aws.amazon.com/states/home?region=us-west-2#/statemachines/view/arn:aws:states:us-west-2:732052188396:stateMachine:idseq-prod-index-generation-state-machine) which succeeds or fails as a whole. The components are hooked up into a DAG of dependencies.
  * There exists dev and staging versions of the state machine.
  * The state machine is currently set to run by the `every_lunar_month` [cloudwatch event rule](https://us-west-2.console.aws.amazon.com/cloudwatch/home?region=us-west-2#rules:name=every_lunar_month).
  * Success and failure alerts are sent to IDseq internal Slack.
  * The PR that introduced the state machine [is here](https://github.com/chanzuckerberg/idseq/pull/73/files)

### Copy Required Data from NCBI to S3

  * The files above are copied automatically by the [script here](https://github.com/chanzuckerberg/idseq/blob/master/workflows/docker-index-generation/download_index_sources.py).
  * The list of files downloaded are listed in the Overview section

### Build Index from  NT

  * This should execute in 24 to 72 hours (took ~51 hrs in Feb 2020).
  * The index is built with gsnap on **nt** through [a bash script](https://github.com/chanzuckerberg/idseq/blob/master/workflows/docker-index-generation/generate-index-gsnap.sh). It could be kicked off as part of the [submit_idseq_update_jobs](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/functions/submit_idseq_update_jobs?tab=graph) lambda function mentioned above.
  * `s3://idseq-database/alignment_indexes/<DATESTAMP>/nt_k16.tar` should be generated from this step.

### Build Index from NR

  * This should execute in less than 24 hours.
  * The index is built with rapsearch2 on **nr** through [a bash script](https://github.com/chanzuckerberg/idseq/blob/master/workflows/docker-index-generation/generate-index-rapsearch2.sh). It could be kicked off as part of the [submit_idseq_update_jobs](https://us-west-2.console.aws.amazon.com/lambda/home?region=us-west-2#/functions/submit_idseq_update_jobs?tab=graph) lambda function mentioned above.
  * `s3://idseq-database/alignment_indexes/<DATESTAMP>/nr_rapsearch[.info]` should be generated from this step.


### Build accession2taxid Lookup  Table and nt/nr Lookup Table

  * This should execute in less than 24 hours.
  * The accession2taxid lookup table is generated on all the accession2taxid files under `s3://idseq-database/ncbi-sources/<DATESTAMP>/accession2taxid/` through  [a shell script](https://github.com/chanzuckerberg/idseq/blob/master/workflows/docker-index-generation/generate-index-accessions.sh).
  * A number of critical files will be generated through this step including
    * `s3://idseq-database/alignment_data/<DATESTAMP>/accession2taxid.db`: accession to taxid lookup table
    * `s3://idseq-database/alignment_data/<DATESTAMP>/taxid2wgs_accession.db`: taxon to list of whole genome accessions
    * `s3://idseq-database/alignment_data/<DATESTAMP>/nr_loc.db`: accession to seqeunce location info in nr
    * `s3://idseq-database/alignment_data/<DATESTAMP>/nt_loc.db`: accession to seqeunce location info in nt
  * The log file of the cloud init script run should also be copied over: `s3://idseq-database/alignment_data/<DATESTAMP>/ACCESSIONS_cloud-init-output.log`


### Build Taxonomy and Lineage Database

  * This should execute in less than 1 hour.
  * The index is built with gsnap on taxdump.tar.gz through [a shell script](https://github.com/chanzuckerberg/idseq/blob/master/workflows/docker-index-generation/generate-index-lineages.sh).
  * A number of critical files will be generated including
    * `s3://idseq-database/taxonomy/<DATESTAMP>/taxid-lineages.db`: taxon to lineage lookup table
    * `s3://idseq-database/taxonomy/<DATESTAMP>/deuterostome_taxids.txt`: deuterostome list
    * `s3://idseq-database/taxonomy/<DATESTAMP>/taxid-lineages.csv.gz`: lineage csv used for idseq-web taxon_lineage table
