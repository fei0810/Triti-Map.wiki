### Modifying the sample information file `cample.csv`

The sample information is a comma-separated CSV file that includes the sample name, sequencing type, bulk genotype, and file location of the data.

Triti-Map can accept 2 sets of input data with only pools or 4 sets of input data containing both pools and parents. To improve mutation identification and assembly, it is recommended to use ChIP-seq data with 2-3 different histone modifications, such as H3K27me3, H3K4me3 and H3K36me3.

**Description**

- `sample`: the name of the sample, each sample name should be unique.
- `bulk`: the name of the bulk, the names of different samples belonging to the same bulk should be the same; if the parents are included, the names of the parents and the corresponding bulk should also be the same.
- `type`: sample data type, this column can be filled with either **pool** (corresponding to bulk data) or **parent** (corresponding to parent data).
- `genotype`: genotype of the trait-related genes, either **recessive** (corresponding to recessive) or **dominant** (corresponding to dominant), or **unknown** if you not sure.
- `marker`: sequencing type, such as h3k36me3, h3k27me3, RNAseq and WGS, etc. This column is used to distinguish different samples from the same bulk.
- `fq1` and `fq2`: the specific paths of sequencing files R1 and R2, **absolute paths need to be used**.


**Example 1**

A typical multiple-modification ChIP-seq sample information file sample.csv is shown below. The input file is 2 sets of bulk data without parents, where each bulk contains ChIP-seq data with 3 different histone modifications.

```
sample,bulk,type,genotype,marker,fq1,fq2
res1,Res,pool,dominant,h3k27me3,/data/path/Res_H3K27me3_R1.fq.gz,/data/path/Res_H3K27me3_R2.fq.gz
res2,Res,pool,dominant,h3k36me3,/data/path/Res_H3K36me3_R1.fq.gz,/data/path/Res_H3K36me3_R2.fq.gz
res3,Res,pool,dominant,h3k4me3,/data/path/Res_H3K4me3_R1.fq.gz,/data/path/Res_H3K4me3_R2.fq.gz
sus1,Sus,pool,recessive,h3k27me3,/data/path/Sus_H3K27me3_R1.fq.gz,/data/path/Sus_H3K27me3_R2.fq.gz
sus2,Sus,pool,recessive,h3k36me3,/data/path/Sus_H3K36me3_R1.fq.gz,/data/path/Sus_H3K36me3_R2.fq.gz
sus3,Sus,pool,recessive,h3k4me3,/data/path/Sus_H3K4me3_R1.fq.gz,/data/path/Sus_H3K4me3_R2.fq.gz
```

**Example 2**

WGS bulk data with parents:

```
sample,bulk,type,genotype,marker,fq1,fq2
res1,Res,pool,dominant,wgs,/data/path/Res_wgs_R1.fq.gz,/data/path/Res_wgs_R2.fq.gz
sus1,Sus,pool,recessive,wgs,/data/path/Sus_wgs_R1.fq.gz,/data/path/Sus_wgs_R2.fq.gz
resp,Res,parent,dominant,wgs,/data/path/data/p_Res_wgs_R1.fq.gz,/data/path/data/p_Res-wgs_R2.fq.gz
susp,Sus,parent,recessive,wgs,/data/path/data/p_Sus_wgs_R1.fq.gz,/data/path/data/p_Sus_wgs_R2.fq.gz
```

**Example 3**

RNA-seq pool data without parent:

```
sample,bulk,type,genotype,marker,fq1,fq2
res1,Res,pool,dominant,rnaseq,/data/path/Res_rnaseq_R1.fq.gz,/data/path/Res_rnaseq_R2.fq.gz
sus1,Sus,pool,recessive,rnaseq,/data/path/Sus_rnaseq_R1.fq.gz,/data/path/Sus_rnaseq_R2.fq.gz
```
