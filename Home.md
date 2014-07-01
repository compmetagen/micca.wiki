[[images/micca_logo.png]]

`micca` is a open-source pipeline that exploits several tools able to filter, cluster sample reads and annotate the identified **Operational Taxonomic Units** (OTUs) against a reference database. It can be used with any kind of reads obtained by different sequences as **Roche 454** or **Illumuna**. `micca` is composed by several executable Python scripts and wraps lots of external applications. Main features:
* supports gapped alignment and IUPAC codes for primer trimming
* quality filtering with sliding windows
* denovo and reference-based clustering (Greengenes, Silva and UNITE QIIME-formatted databases are supported)
* denovo chimera filtering
* taxonomy assignment with RDP classifier and BLAST+ (Greengenes, Silva and UNITE QIIME-formatted databases are supported)
* denovo and template multiple sequence alignment (MSA)
* phylogenetic tree reconstruction

## Resources
* [Download](https://github.com/compmetagen/micca/releases)
* [Documentation](https://compmetagen.github.io/micca/docs/current)

## Quick Start
**micca-preproc** - Primers trimming both in the 5' and 3', quality filtering, length-thresholding:
```sh
$ micca-preproc sample1.fastq sample2.fastq -f AGGATTAGATACCCTGGTA -r GTCGTCAGCTCGTGYYG -q 20 -l 200 -o pre
```

**micca-otu-denovo** - Denovo clustering, chimera filtering, taxonomy assignment with the RDP classifier:
```sh
$ micca-otu-denovo pre/sample1.fastq pre/sample2.fastq -s 0.97 -c -t rdp -o otus
```

**micca-phylogeny** - Multiple alignment and phylogenetic tree
```sh
$ micca-phylogeny otus/representatives.fasta --alignment=denovo_muscle -o phylo
```