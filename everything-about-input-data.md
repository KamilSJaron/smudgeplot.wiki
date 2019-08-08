## Input data

Smudgeplot performs a kmer spectra analysis therefore anything with small error rate and decent coverage can be used as input, which in nowadays practically means - Illumina.

Smudgeplot scales for any side of the input dataset and it's alway the more the better, therefore we recommend to use all the sequencing data you have. The bare minimum of coverage that could possible work is 10x per ploidy, but this really requires libraries to be PCR-free and very nicely done and sequenced (i.e. coverage variation to be as low as it can get). The more coverage variation there is, the more coverage is needed to actually produce a meaningful smudgeplot.

The coverage variation is dependent on many things

 - how recent the sequencing is (Illumina actually improved a lot in the last 5 years).
 - how many rounds of PCR were involved in the library prep (the less the better).
 - whether the genome was amplified by whole genome amplification technique
 - variation in CG content along its chromosomes (more variation can lead to greater variation in coverages).

 We don't directly estimate coverage variation in smudgeplot, but you can sort of see it on how "blury" the smudges are, you can also see it on the kmer profile produced by GenomeScope, the wider the coverage distributions are, the more variation is there.

To sum up, if you have >100x per haplotype, the smudgeplot should be really nice.
If you have nice libraries and >25x per haplotype, the smudgeplot should be really nice. If you have less than that or there is something else going on (like whole genome amplification), smudgeplot probably won't be very informative.

##### Why PCR libraries or WGA are problematic?

PCR and whole genome amplification especially (WGA) increase variance in coverage. For example, if my genome is sequenced on 30x using PCR free libraries, majority of positions in the genome will be sequenced let's say 20 - 40x and practically all of them will be between 10 - 50x. However, the same coverage with PCR will lead to certain positions with coverage 200x and others not sequenced at all. It practically means that the smudges no the smudgeplot will be way more smudgy (blurry/blended/?) and that needs to me compensated with a lot of coverage. We have successfully made a reasonable smudgeplot of a sample with WGA and ~100x, trying with less is playing with fire.

### Can I use mate pairs?

Theoretically you can. If you have sufficient coverage from pair-end / single end reads (>50x), I would probably try without mate pairs first.

The reason is that mate pair library is constructed using circularization of fragments using linker adapters and subsequent fragmentation and pair-end sequencing.
This process is way more complicated than simple pair-end sequencing and results in lot of adapters sequenced. For the same reason mate-pairs are rarely used for genome assembly (they are rather used for scaffolding).

However, we have never tried it with mate pairs. Maybe my worry is not in place and maybe it will work just find. If you try, definitely let me know :-).

### Garbage in, garbage out

I am not trying to be mean. But if your smudgplot looks like a mess, it's very likely that your assembly will also be a mess, because smudgeplot is a direct visualization of your data.
More the smudges are separated, more chances there are that the assembler will be able to guess how many times the kmer is in the genome.
