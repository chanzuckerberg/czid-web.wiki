Dated: Mar 15, 2019.

The sequence of steps that we call "host filtering" is as follows:
(1) STAR to filter out host
(2) Trimmomatic to trim Illumina adapters
(3) Quality filter using PriceSeq
(4) CD-HIT-DUP to collapse duplicate reads
(5) LZW complexity filter
(6) Bowtie2 to filter out host
(7) subsampling to 1 million fragments (reads/read-pairs) if > 1M remain after step (5)
(8) GSNAP to filter out host

- The "Passed QC" percentage exclusively refers to steps (2) & (3). It is the percentage of reads going into Trimmomatic that made it past PriceSeq.

- The "Non-host reads" percentage is a misnomer. It refers to the fraction of reads that came out of step (8) compared to what went in at step (1). For example, any reads that got collapsed as duplicates will look as if they had been removed during "host filtering", *even though they DIDN'T map to the host genome*.
Same for anything that got weeded out in the LZW filter steps.

- If no reads pass step (5), step (5) will be retried with a relaxed threshold.

- You can have complete visibility into the numbers of reads remaining after each step by navigating to the "Results folder" in the sample Details tab.