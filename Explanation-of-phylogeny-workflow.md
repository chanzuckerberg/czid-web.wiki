### How is the phylogenetic tree built?
The tree topology is estimated in a reference-free manner using the [kSNP3 package](https://academic.oup.com/bioinformatics/article/31/17/2877/183216). This method identifies k-mers that are shared between samples, except for the central character in the k-mer. Differences in the central characters of k-mers are counted as SNPs separating the samples. Once a distance matrix has been estimated in this way, the phylogenetic tree is built using the principle of maximum parsimony.

### How should branch lengths be interpreted?
It is a peculiarity of the kSNP3 method that branch lengths only have relative meanings, not absolute ones. Branch lengths should not be used for estimation of divergence times, only for estimation of tree topology.

### How are NCBI references chosen?
For each sample, we recover the NCBI accession that had the most reads mapped to it during GSNAP alignment (within the chosen species/genus). We include that NCBI accession on the tree for context. In principle, one NCBI reference will be added per sample, but it is possible that multiple samples share the same top NCBI match.