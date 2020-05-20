Welcome to the smudgeplot wiki! The basic [[idea]] is to visualize kmer pairs that are similar, most likely homologous, to understand the genome structure. The tool intended for genome profiling (assembly-less understanding of genomes from sequencing reads) in combo with [Genomescope](https://github.com/tbenavi1/genomescope). A good introduction to the whole idea of genome profiling is [the manuscript](https://doi.org/10.1101/747568 ) introducing the two tools.

## Installation

Check [[installation]] wiki page.

## Documentation

The program has a single access point - a script called `smudgeplot.py`:

```
usage: smudgeplot.py <task> [options]
```

Currently there are three different tasks you can perform using the program:

- [[cutoff|smudgeplot-cutoff]]: Calculate meaningful values for lower/upper kmer histogram cutoff.
- [[hetkmers|smudgeplot-hetkmers]]: Calculate unique kmer pairs from a Jellyfish or KMC dump file.
- [[plot|smudgeplot-plot]]: Generate 2d histogram; infere ploidy and plot a smudgeplot.
<!-- - [[map]]: Map kmers of individual smudges to a genome. -->

For specific questions you can check [[FAQ]]. If you discover any feature that would have missing, wrong, or even a strange description. [open an issue](https://github.com/KamilSJaron/smudgeplot/issues/new/choose) or drop us an email.

## Running smudgeplot

Check [[everything about input data]] for smudgeplot. Or follow the one nice tutorial guiding the analysis all the way from raw reads to the final smudgeplot. If you feel like making a new one, or if you wish us to try make another species; feel free to contribute or leave us a comment :-).

- [[tutorial strawberry]]
- [[tutorial saccharomyces]]

## Citation

GenomeScope 2.0 and Smudgeplots: Reference-free profiling of polyploid genomes
Timothy Rhyker Ranallo-Benavidez, Kamil S. Jaron, Michael C. Schatz
bioRxiv 747568; doi: https://doi.org/10.1101/747568
