## Genome and annotation files

Triti-Map mapping DNA-seq(ChIP-Seq and WGS data) to genome file with bwa-mem2, and mapping RNA-Seq data to genome file with STAR. Before formal analysis, you need to prepare relevant genomes and annotation files and build index files.

The genome and annotation files of some sequenced species of Triticeae can be downloaded through the following link.

- [_Triticum aestivum_](http://plants.ensembl.org/Triticum_aestivum/Info/Index)
- [_Triticum turgidum_](http://plants.ensembl.org/Triticum_turgidum/Info/Index)
- [_Triticum dicoccoides_](https://plants.ensembl.org/Triticum_dicoccoides/Info/Index)
- [_Hordeum vulgare_](http://plants.ensembl.org/Hordeum_vulgare/Info/Index)
- [_Aegilops tauschii_](https://plants.ensembl.org/Aegilops_tauschii/Info/Index)
- [_Triticum urartu_](http://www.mbkbase.org/Tu/)

### Building a genome index file

```
conda activate tritimap
# bulid gatk genome index
gatk CreateSequenceDictionary -R /genome/path/genome.fasta
# build samtools genome index
samtools faidx /genome/path/genome.fasta
```

### Building an index file for the alignment software

DNA-seq data use [bwa-mem2](https://github.com/bwa-mem2/bwa-mem2) .

```
bwa-mem2 index /genome/path/genome.fasta
```

RNA-seq data use [STAR](https://github.com/alexdobin/STAR) .

For example:

```
STAR --runThreadN 30 --runMode genomeGenerate \
--genomeDir /star/index/path/genome_star \
--genomeFastaFiles /genome/path/genome.fasta \
--sjdbOverhang 100 \
--sjdbGTFfile /anntotaion/path/genome.gtf \
--genomeChrBinNbits 18 \
--limitGenomeGenerateRAM 50805727274
```

When using STAR to construct a hexaploid wheat genome index, parameters are required `--limitGenomeGenerateRAM` to increase available memory. The value varies slightly from genome to genome.

When running Triti-Map, Triti-Map automatically detects if there is a correct matching index file based on the genome file path.
