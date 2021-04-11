### Interval Mapping Module Results

The Interval Mapping Module results are located in the directory `06_regionout`, the `xxx` and `yyy` in the following file names indicate the pool names in the `sample.csv` file.

```
06_regionout
├── xxx_yyy_snpindex_input.txt
├── xxx_yyy_qtlseqr_output.txt
├── xxx_yyy_qtlseqr_raw_region.txt
├── xxx_yyy_qtlseqr_filter_region.txt
├── xxx_yyy_qtlseqr_filter_snpinfo.txt
├── xxx_yyy_qtlseqr_filter_indelinfo.txt
├── xxx_yyy_qtlseqr_filter_snp.bed
├── xxx_yyy_qtlseqr_filter_indel.bed
├── xxx_yyy_qtlseqr_SNPcounts_line.pdf
├── xxx_yyy_qtlseqr_SNPcounts_point.pdf
├── xxx_yyy_qtlseqr_SNPindex_line.pdf
├── xxx_yyy_qtlseqr_SNPindex_point.pdf
└── xxx_pool_vs_yyy_pool_candidateregion_1.pdf
```

- `xxx_yyy_snpindex_input.txt` SNP input file for Interval Mapping analysis
- `xxx_yyy_qtlseqr_output.txt` QTLseqr SNP result information obtained by Delta SNPindex analysis
- `xxx_yyy_qtlseqr_raw_region.txt` QTLseqr Raw interval result information from Delta SNPindex analysis
- `xxx_yyy_qtlseqr_filter_region.txt` High confidence trait-related interval information by filtering
- `xxx_yyy_qtlseqr_filter_snpinfo.txt` SNP information in the high confidence interval
- `xxx_yyy_qtlseqr_filter_indelinfo.txt` INDEL information in the high confidence interval
- `xxx_yyy_qtlseqr_filter_snp.bed` SNP bed format file for the high confidence interval, **which can be annotated in Triti-Map online analysis platform**
- ` xxx_yyy_qtlseqr_filter_indel.bed` INDEL bed format file in the high confidence interval
- `*.pdf` pdf file for visualization of the results, including all chromosome Delta SNPindex, snp counts plots, and Delta SNPindex plots for each high confidence interval

Generally speaking, the results that are most worthy of further analysis are `xxx_yyy_qtlseqr_filter_region.txt`, `xxx_yyy_qtlseqr_filter_snpinfo.txt` and `xxx_yyy_qtlseqr_filter_indelinfo.txt`.