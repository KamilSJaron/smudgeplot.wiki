#  Smudgeplot of strawberries

Let's get the data from [the NCBI strawberry project PRJDB3320](https://www.ncbi.nlm.nih.gov//bioproject/PRJDB3320). To complete this tutorial you will need about 300GB of disk space and about 200GB of RAM memory and 8 cores. Yes, it's a lot, don't try it on your laptop, you should discuss this with your local cluster guru.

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
echo DRR013884_1.fastq.gz DRR013884_2.fastq.gz > FILES # create a file with both the raw read files
kmc -k21 -m64 -ci1 -cs10000 @FILES kmer_counts tmp # run kmc
```

We expect coverage to be enormous therefore we can just chose a really high cutoff hopefully filtering out all the sequencing errors. Now let's extract all the kmers with coverage >100x and <3000x.

```bash
kmc_dump -ci100 -cx3000 kmer_counts kmer_k21.dump
```

The file `kmer_k21.dump` is a plain text file. You can check how it looks like and count how many kmers we have actually extracted

```bash
head kmers_k21.dump # just to see how the file looks like
wc -l kmer_k21.dump
```
there are XXX kmers, we can expect XXX memory and approx XXX of hours of computation to get all the kmer pairs.

```
hetkmers.py -k 21 -t 8 -o kmer_pairs < kmer_k21.dump
```

now we got a file `kmer_pairs_coverages_2.tsv` that contains kmer coverages. 

### 3. Generate a smudgeplot

We need to feed the coverage file to the R script that will plot the smudgeplot and estimate ploidy, specify

```
smudgeplot.R -i kmer_pairs_coverages_2.tsv -o f_iinumae -t "Fragaria iinumae"
```

And that's it. Now a smugleplot are plotted on both the linear (`f_iinumae_smudgeplot.png`) and the log scale (`f_iinumae_smudgeplot_log10.png`). All the information is embedded in the figures, but it's also saved in `f_iinumae_summary_table.tsv` file. And this is how it should look:

(TODO add smudgeplot)

We see that the this _Fragaria_ species is indeed diploid. We also have a very precise estimate of haploid genome coverage (XXX).

```
cd ..
```

(test run is running now)

## Polyploid strawberry

Alright, I do admit that prediction of a diploid genome to be diploid is not the most impressive software demonstration. Let's see if we will be able to predict the genome ploidy of the cultivar hybrid species _F. ananassa_

### 1. Get data

Here we want to download 4 libraries, so I made this small for loop that will fetch the data

```bash
mkdir -p strawberry_ananassa && cd strawberry_ananassa
for lib in DRR013873 DRR013874 DRR013875 DRR013877; do
    libdir=$(echo $lib | cut -b 1-6)
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/$libdir/$lib/"$lib"_{1,2}.fastq.gz
done
```

