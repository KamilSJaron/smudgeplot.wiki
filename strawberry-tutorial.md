---

Note: This is a tutorial using [smudgeplot v0.2.0](https://github.com/KamilSJaron/smudgeplot/releases/tag/v0.2.0), to see this tutorial using [version v0.1.3](https://github.com/KamilSJaron/smudgeplot/releases/tag/v0.1.3) look at

This is a tutorial using [smudgeplot v0.2.1](https://github.com/KamilSJaron/smudgeplot/releases/tag/v0.2.1)

Previous versions:
 - [version v0.1.3](https://github.com/KamilSJaron/smudgeplot/releases/tag/v0.1.3) - [the corresponding version of this page](https://github.com/KamilSJaron/smudgeplot/wiki/strawberry-tutorial/d80217c66420ac1ef2b935329725f9e23e6db6de).
 - [version v0.2.0](https://github.com/KamilSJaron/smudgeplot/releases/tag/v0.2.0) - [the corresponding version of this page](https://github.com/KamilSJaron/smudgeplot/wiki/strawberry-tutorial/bb26ef8829f4556ddc25358d01762a8cb2ea094b).

---

#  Strawberry Smudgeplot

Let's get the data from [the NCBI strawberry project PRJDB3320](https://www.ncbi.nlm.nih.gov//bioproject/PRJDB3320) published originally in [Hirakawa et al. 2014](https://www.ncbi.nlm.nih.gov/pubmed/24282021). To complete this tutorial you will need 16 cores, about 200GB of RAM memory, 300GB of disk space and several hours of computations.

## Diploid strawberry

We will warm up on a diploid species _Fragaria iinumae_ and then we will do the famous octoploid strawberry _F. ananassa_.

### 1. Get data

_F. iinumae_ has reads in SRA under accession DRR013884, we can download them from ebi ftp server (it will take a while, it's quite a lot of data):

```bash
mkdir -p strawberry_iinumae && cd strawberry_iinumae
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/DRR013/DRR013884/DRR013884_1.fastq.gz
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/DRR013/DRR013884/DRR013884_2.fastq.gz
```

great, we got 70.1GB of data, 109G base pairs, corresponding to approximately 500x of the ~200M _Fragaria_ genome. It's useful to know a bit idea about the expected genome coverage.

### 2. Extract kmer pairs

Now we would like to build a database of all 21-mers using kmc

```bash
mkdir tmp # create a directory for temporary files
ls DRR013884_1.fastq.gz DRR013884_2.fastq.gz > FILES # create a file with both the raw read files
kmc -k21 -t16 -m64 -ci1 -cs10000 @FILES kmer_counts tmp # run kmc
```

We expect coverage to be enormous therefore we can just chose a really high cutoff hopefully filtering out all the sequencing errors. Now let's extract all the kmers with coverage >100x and <3000x.

```bash
kmc_dump -ci100 -cx3000 kmer_counts kmer_k21.dump
```

The file `kmer_k21.dump` is a plain text file. You can check how it looks like and count how many kmers we have actually extracted

```bash
head kmer_k21.dump # just to see how the file looks like
wc -l kmer_k21.dump # count number of kmers are in the dump file
```
there are ~170M kmers, we can approximate the RAM memory requirement by multiplying the number by 350, so approx 60GB. We can expect the kmer pairs to be extracted in ~two of hours of computation.

```
smudgeplot.py hetkmers -o kmer_pairs < kmer_k21.dump
```

now we got a file `kmer_pairs_coverages.tsv` that contains kmer pair coverages.

### 3. Generate a smudgeplot

We need to feed the coverage file to the R script that will plot the smudgeplot and estimate ploidy, specify input file (`-i`), output name (`-o`) and a title for the plot so you will know what are you looking at (argument `-t`). We also filter out one percent of kmers with the highest coverage (the quantile filter) since it makes a nicer zoom to relevant area of the figure

```
smudgeplot.py plot -o f_iinumae -t "Fragaria iinumae" -q 0.99 kmer_pairs_coverages.tsv
```

And that's it. Now a smugleplot are plotted on both the linear (`f_iinumae_smudgeplot.png`) and the log scale (`f_iinumae_smudgeplot_log10.png`). All the information is embedded in the figures, but it's also saved in `f_iinumae_summary_table.tsv` file. Sometimes it's easier to look at the logscale smudges sometimes non-tranformed. This time log transformation made a clear picture

![](https://user-images.githubusercontent.com/8181573/46482874-bf4a4d00-c7f6-11e8-920d-7aae44a8db18.png)

Oh heck, this _Fragaria_ species seems to be tetraploid OR a species with a lot of closely related paralogs (approximately twice more than heterozygous loci). The reason is that we searched for loci that are exactly one SNP from each other, if there are two homozygous loci that are exactly one nucleotide different, I will pick them up as AABB. If the smudge would be strong around AAAB, the evidence for tetraploidy would be stronger since such paralog structure would be more than peculiar. Alright, is this a tetraploid??

All the literature I found were talking about this species as the basal branching _Fragaria_ lineage that is diploid. However in [Potter et al. 2000](https://www.jstor.org/stable/2666646?seq=1#metadata_info_tab_contents) they found an octoploid strawberry plant that was determined as _Fragaria iinumae_ and reclassified subsequently. Maybe this individual that was sequenced is also a hybrid, but more likely it's just the duplication story and false inference from the side of smudgeplot?! Just to make sure that I have not done something stupid I run also [GenomeScope](https://github.com/tbenavi1/genomescope) (a step I have omitted at the beginning).

```
kmc_tools transform kmer_counts histogram kmer_k21.hist -cx10000
Rscript genomescope.R -i kmer_k21.hist -k 21 -p 2 -o . -n Fiinumae_genomescope
```

![](https://user-images.githubusercontent.com/8181573/46483010-ff113480-c7f6-11e8-9455-8f6a720ff72d.png)

Alright, the haploid genome size estimate is ~200M assuming diploidy, suggesting that it's indeed not tetraploid. Furthermore The heterozygosity is really low (0.17%) which explains why duplication signal is relatively stronger than the heterozygosity signal. We also see that the duplication bump (the third peak in the histogram) is indeed quite high. I am very intrigued that so many of the duplications are so recent that it made the smudgeplot so confusing.

I must admit, this was not the best example. I did not know how it's going to end up when I started.

```
cd ..
```

## Polyploid strawberry

Let's see if we will be able to predict the genome ploidy of the cultivar hybrid species _F. ananassa_.

### 1. Get data

Here we want to download 4 libraries, so I made this small for loop that will fetch the data

```bash
mkdir -p strawberry_ananassa && cd strawberry_ananassa
for lib in DRR013873 DRR013874 DRR013875 DRR013877; do
    libdir=$(echo $lib | cut -b 1-6)
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/$libdir/$lib/"$lib"_{1,2}.fastq.gz
done
```
### 2. Calculate kmer pairs

Let's count kmers using kmc. This time we are not that sure what we are dealing with, so we want to extract a histogram of kmers as well to determine L and U:

```bash
ls *.fastq.gz > FILES
kmc -k21 -m64 -ci1 -cs10000 @FILES kmer_counts tmp
kmc_tools transform kmer_counts histogram kmer_k21.hist
```

I would like to see the kmer spectra first before deciding about L and U. It also help not to fall into the same trap as with the _F. iinumae_ smudgeplot.

```bash
Rscript genomescope.R -i kmer_k21.hist -k 21 -p 2 -o . -n Fananassa_genomescope 10000
```

The histogram:

![](https://user-images.githubusercontent.com/8181573/46479677-e3eef680-c7ef-11e8-8353-28ead5693ab1.png)

The log-log histogram of the same data

![](https://user-images.githubusercontent.com/8181573/46479640-cfaaf980-c7ef-11e8-87bf-e205318cd904.png)

It seems that the haploid genome coverage is ~60x (visible on the non-tranformed histogram), then we also see on the log-log histogram that the last big bump is somewhere bellow 1000x. We can either decide just form the histograms (L=30 and U=2000 would be reasonable choice to me) or we can run script `kmer_cov_cutoff.R` to estimate it from the histogram using a simple algorithm for detection of local minima. The script return L=26 and U=600. These are perhaps also alright values, but just to be sure that we capture also duploications in the polyploid genome we choose U twice higher. While dumping kmers we can directly pipe them to the scripts for the computation of the kmer pairs. Note that this process might require up to 200GB of RAM, there are many more kmers than in the previous species.

```bash
L=$(smudgeplot.py cutoff kmer_k21.hist L) # 26
U=1200
kmc_dump -ci$L -cx$U kmer_counts /dev/stdout | smudgeplot.py hetkmers -o kmer_pairs
```

### 3. Generate smudgeplot

Finally we run smudgeplot

```bash
smudgeplot.py plot -o f_ananassa kmer_pairs_coverages.tsv
```

Last time I have shown log transformed smudges, this time I plot the data on a linear scale because smudges are too much overlapping and due to log scale one could not see so clearly the edges of smudges.

![](https://user-images.githubusercontent.com/8181573/56972012-8abf2980-6b6a-11e9-9c11-1206aad84ef1.png)

Wow, finally something interesting. It looks like we are dealing with an octaploid and the evidence seems robust since it comes mostly from AAAAAABB loci (the legend is not showing smudges with more than 6 letters, to see the smudges check out the `summary_table.tsv` file). It also seems that the genome structure is AAAABBCC, where A and B are more closely related than C (because the smudge AAAAAABB is the brightest) and because there is quite bright AAAABB smudge suggesting senario where two haplotypes (let's say CC) do have a fixed indel and therefore we detect them as a hexploid loci. Analogically we could interpret the AABB smudge...

I could discuss this a whole day long, but I guess you got the point, so that's it. You made a really beautiful "smudgeplot alla fragola" and now you are ready for your own data.

## What more?

Wanna try something without my help? You can do another strawberry species like diploid _Fragaria nipponica_ with accesion DRR013885. Tweet about it (#smudgeplot), let us know how it went.

Or even better, you can try one of [the species we discussed](https://github.com/tbenavi1/smudgeplot/issues/17) that could be interesting and make such tutorial out of it, we will be happy to add it to the wiki.

