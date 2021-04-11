### Assembly Module Results

The Assembly Module results are located in the directory `07_assembleout`, the `xxx` in the following file names indicate the pool names in the `sample.csv` file.

```sh
07_assembleout
├── xxx_merge_denovo_scaffolds.fasta
├── xxx_candiadate_denovo.fasta
├── xxx_candidate_denovo2ref.info.txt
├── xxx_candiadate_denovo_pfam_anno.fasta
├── xxx_candiadate_denovo_pfam_anno.txt
├── xxx_candiadate_denovo_blast_anno.txt
├── xxx_unmap_denovo.fasta
├── xxx_unmap_denovo_pfam_anno.fasta
├── xxx_unmap_denovo_pfam_anno.txt
└── xxx_unmap_denovo_blast_anno.txt
```

- `*_merge_denovo_scaffolds.fasta`: pool-specific sequences that do not match the reference genome properly
- `*_candiadate_denovo.fasta`: pool-specific sequences that cannot be matched normally with the reference genome and partially matched with the trait-related region
- `*_candidate_denovo2ref.info.txt`: Information on the position of `*_candiadate_denovo.fasta` sequences relative to the reference genome
- `*_candiadate_denovo_pfam_anno.txt`: `*_candiadate_denovo.fasta` sequence function annotation results
- `*_candiadate_denovo_pfam_anno.fasta`: the functional sequence in `*_candiadate_denovo.fasta`.
- `*_candiadate_denovo_blast_anno.txt`: similarity annotation information of the functional sequences
- `*_unmap_*`: indicates the sequence information that does not match with the reference genome at all, corresponding to `*_candidater_*`

Generally speaking, the results that are most worthy of further analysis are `*_candiadate_denovo_pfam_anno.txt`, `*_candiadate_denovo_blast_anno.txt` and `xxx_candiadate_denovo_pfam_anno.fasta`.