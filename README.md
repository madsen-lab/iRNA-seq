# iRNA-seq

iRNA-seq is a computational method for genome-wide assessment of acute transcriptional regulation from total RNA-seq data. It uses reads that map to introns as a proxy for ongoing transcription, so that changes in transcriptional activity can be detected from standard total RNA-seq experiments.

> Madsen JGS\*, Schmidt SF\*, Larsen BD, Loft A, Nielsen R, Mandrup S. **iRNA-seq: computational method for genome-wide assessment of acute transcriptional regulation from total RNA-seq data.** *Nucleic Acids Research* 43(6):e40 (2015). [PubMed](https://pubmed.ncbi.nlm.nih.gov/25564527/)

This repository holds version 1.1 of the pipeline, which was previously distributed as an archive from the University of Southern Denmark.

## Installation

The pipeline is a set of Perl and R scripts, so there is nothing to compile.

1. Clone the repository:

   ```bash
   git clone https://github.com/madsen-lab/iRNA-seq.git
   cd iRNA-seq
   ```

2. Download the annotation files for the genome(s) you need from the [v1.1 release](https://github.com/madsen-lab/iRNA-seq/releases/tag/v1.1) and extract them into `data/`:

   ```bash
   wget https://github.com/madsen-lab/iRNA-seq/releases/download/v1.1/iRNA-data-hg19.tar.gz
   tar -xzf iRNA-data-hg19.tar.gz -C data/
   ```

   | Genome | File |
   |---|---|
   | Human hg19 | `iRNA-data-hg19.tar.gz` |
   | Human hg38 | `iRNA-data-hg38.tar.gz` |
   | Mouse mm9 | `iRNA-data-mm9.tar.gz` |
   | Mouse mm10 | `iRNA-data-mm10.tar.gz` |
   | Rat rn5 | `iRNA-data-rn5.tar.gz` |
   | Fly dm3 | `iRNA-data-dm3.tar.gz` |

   These files are too large to keep in the repository itself, which is why they are attached to the release.

## Dependencies

- Perl (tested with version 5.10.1)
- [R](https://www.r-project.org/) with the [edgeR](https://bioconductor.org/packages/edgeR/) package
- `featureCounts` from the [Subread](https://subread.sourceforge.net/) package
- For adding new genomes only: `bedToGenePred` and `genePredToGtf` from the [UCSC tools](http://hgdownload.cse.ucsc.edu/admin/exe/), and a MySQL client

## Usage

Compare two conditions:

```bash
perl iRNA.pl -a [condition A SAM/BAM files] -b [condition B SAM/BAM files] \
  -group [grouping levels] -g [genome] -count [exon|intron|gene|pol] \
  -p [processes] -s [0 = unstranded (default), 1 = stranded, 2 = reversely stranded] \
  -n [name] -dir [output directory]
```

Count reads only:

```bash
perl iRNA.pl -mode Count -a [SAM/BAM files] -count [exon|intron|gene|pol] \
  -p [processes] -s [0|1|2] -n [name] -dir [output directory]
```

The `-count` option sets the features to quantify. `pol` excludes the first 500 bp of every gene from the counted regions. Run `perl iRNA.pl` without arguments for the full list of options.

## Testing

Six test BAM files are available from the original distribution: [iRNA-v1.0-test.tar.gz](http://bioinformatik.sdu.dk/solexa/webshare/iRNA/iRNA-v1.0-test.tar.gz). Download and extract them, get the hg19 annotation files as described above, and run:

```bash
perl iRNA.pl -a TNF1.bam TNF2.bam TNF3.bam -b Veh1.bam Veh2.bam Veh3.bam \
  -g hg19 -group 1 2 3 1 2 3 -n Test -count exon
```

This should produce a file called `Test.txt` in the current directory.

## Adding genomes

`AddGenome.sh` downloads gene annotation from UCSC and builds the files in `data/` and `ann/` for a new genome. Before running it, set `INSTALLDIR` at the top of the script to the folder you cloned this repository into.

## License

MIT. See [LICENSE](LICENSE).
