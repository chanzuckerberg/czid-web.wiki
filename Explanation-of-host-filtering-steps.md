Dated: Oct 10, 2018.

The sequence of steps that we call "host filtering" is as follows:
(1) STAR to filter out host
(2) Quality filter using PriceSeq
(3) CD-HIT-DUP to collapse duplicate reads
(4) LZW complexity filter
(5) Bowtie2 to filter out host
(6) subsampling to 1 million fragments (reads/read-pairs) if > 1M remain after step (5)
(7) GSNAP to filter out host

- The "Passed QC" percentage exclusively refers to step (2). It is the percentage of reads going into PriceSeq that came out the other end.

- The "Non-host reads" percentage is a misnomer. It refers to the fraction of reads that came out of step (7) compared to what went in at step (1). For example, any reads that got collapsed as duplicates will look as if they had been removed during "host filtering", *even though they DIDN'T map to the host genome*.
Same for anything that got weeded out in the LZW filter steps.

- If no reads pass step (4), step (4) will be retried with a relaxed threshold.

- You can have complete visibility into the numbers of reads remaining after each step by navigating to the "Results folder" in the sample Details tab. The file "star_out.cout" will tell you how many reads remained after step (1). The file "priceseq_out.count", how many remained after step (2). And so on, for "cdhitdup_out.count", "lzw_out.count", "bowtie2_out.count", "subsampled_out.count", "gsnap_filter_out.count".