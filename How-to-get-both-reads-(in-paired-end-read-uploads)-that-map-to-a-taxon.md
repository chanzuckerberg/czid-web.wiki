Currently, if you download the reads that map to a taxon, if you uploaded paired-end reads and only one out of the two mapped to that taxon, the downloaded file only contains the read that mapped and omits the other half of the pair.

If you are interested in getting both reads (e.g. to do de novo assembly), you can do the following:
1. Download the reads for the taxon (by hovering over the taxon in the report table and clicking the download link)
![](https://github.com/chanzuckerberg/idseq-web/raw/master/wiki-resources/taxon-only.png)

1. Download all the non-host reads for the sample (by navigating to the details page and clicking on "Non-Host Reads")
![](https://github.com/chanzuckerberg/idseq-web/raw/master/wiki-resources/non-host.png)

1. Download this [python script](https://raw.githubusercontent.com/chanzuckerberg/idseq-web/master/wiki-resources/AllReads.py) and run it on the two files: `./AllReads.py sample_pseudomonas-hits.fasta sample_nonhost.fasta`