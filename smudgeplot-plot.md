

```
usage: smudgeplot plot [-h] [-o O] [-q Q] [-L L] [-n N] [-t TITLE] [-nbins NBINS]
                  [-kmer_file KMER_FILE] [--homozygous]
                  [infile]

Generate 2d histogram for smudgeplot

positional arguments:
  infile                name of the input tsv file with covarages (default
                        "coverages_2.tsv")."

optional arguments:
  -h, --help            show this help message and exit
  -o O                  The pattern used to name the output (smudgeplot).
  -q Q                  Remove kmer pairs with coverage over the specified
                        quantile; (default none).
  -L L                  The lower boundary used when dumping kmers (default
                        min(total_pair_cov) / 2).
  -n N                  The expected haploid coverage (default estimated from
                        data).
  -t TITLE, --title TITLE
                        name printed at the top of the smudgeplot (default
                        none).
  -nbins NBINS          The number of nbins used for smudgeplot matrix (nbins
                        x nbins) (default autodetection).
  -kmer_file KMER_FILE  Name of the input files containing kmer seuqences
                        (assuming the same order as in the coverage file)
  --homozygous          Assume no heterozygosity in the genome - plotting a
                        paralog structure; (default False).
```