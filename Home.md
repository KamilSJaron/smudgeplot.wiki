Welcome to the smudgeplot wiki! The basic [[idea]] is to visualize kmer pairs that are similar, most likely homologous, to understand the genome structure. The tool intended for genome profiling (assembly-less understanding of genomes from sequencing reads) in combo with [Genomescope](https://github.com/tbenavi1/genomescope). A good introduction to the whole idea of genome profiling is [this review](https://genome.cshlp.org/content/early/2025/01/31/gr.279452.124), a formal description of GenomeScope and smudgeplot is [this publication](https://www.nature.com/articles/s41467-020-14998-3).

## Installation

For installation look at README files.

## Documentation

The program has a single access point - a script called `smudgeplot.py`:

```
usage: smudgeplot.py <task> [options]
```

These tasks allow you to extract k-mer pairs out of a k-mer database and generate smudgeplot. We made quite a lot of changes recently and this wiki is not entirely up to data. Most of the ideas are the same between versions (e.g. [[FAQ]] still might be useful for you), but if you are interested in tutorials, make sure you find one that is for the version of smudgeplot you are running. We would recommend to look mainly at the README file and help of smudgeplot for details about all the tasks (`smudgeplot.py --help` to get all the tasks, and `smudgeplot.py <task> --help` for details about parameters).

<!-- Currently there are three different tasks you can perform using the program: -->

<!-- - [[cutoff|smudgeplot-cutoff]]: Calculate meaningful values for lower/upper kmer histogram cutoff. -->
<!-- - [[hetkmers|smudgeplot-hetkmers]]: Calculate unique kmer pairs from a Jellyfish or KMC dump file. -->
<!-- - [[plot|smudgeplot-plot]]: Generate 2d histogram; infere ploidy and plot a smudgeplot. -->
<!-- - [[map]]: Map kmers of individual smudges to a genome. -->


If you discover any feature that would have missing, wrong, or even a strange description. [open an issue](https://github.com/KamilSJaron/smudgeplot/issues/new/choose) or drop us an email.

## Running smudgeplot

Check [[everything about input data]] for smudgeplot. Or follow the one nice tutorial guiding the analysis all the way from raw reads to the final smudgeplot. If you feel like making a new one, or if you wish us to try make another species; feel free to contribute or leave us a comment :-).

Version 0.4 Arched (currently recommended):
- [[BGA24]]
- [[tutorial strawberry]]
- [[tutorial saccharomyces]]

Version 0.3 Oriel (ok for high coverage datasets):
- [[BGA23]]

## Citation

Ranallo-Benavidez, T.R., Jaron, K.S. & Schatz, M.C. GenomeScope 2.0 and Smudgeplot for reference-free profiling of polyploid genomes. Nat Commun 11, 1432 (2020). [https://doi.org/10.1038/s41467-020-14998-3](https://doi.org/10.1038/s41467-020-14998-3)
