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


***

**\*\_candiadate_denovo.fasta**

```
>17655292:chr1A:2501389:378S202M:580:Res
TTTAGTTCTAGCCACATAATTATTTCCAGGATTTTATTAAATGATTTAGTATTTTTACTA
AACCAAAACAAAACAGAACAATAAAAAAAAACTGAAATAGAAAGCAAATAGAAATAAGAG
AGAGAGAGAGAGAGAGAGAGTAGGCCACTAGGCCACTTACCTGGACCTACCTGGCCCAGC
GCCAGGCCACCAACGGCCCAGCCCACCAGCACCTCGCCCGTCGTCTTCCTCCCCTCGCCC
CGAAGCAGCTGCGTGCCAGCAGCAGCGCACACCGGAGGTCTCCACCTCCTGCTTCGCGGT
GGCAGCCTCCCTGGCCTCCTAACCGCGCCACGGAGACACCCGCGGCCCCCTCGACCCTCT
CTGGCTCTCCCTGGACCTCTCTCCCTCCTCTGCTCTCTCCCTACGACGCCACCGAACACG
CCCATCGCCGCCGTTGGCCGTAGCCGCGACCACCGTACCTTCCTAGCCCATCCAACATGC
TCGAGAATTCCGCCTCGACCCCCTCTTTCTTCCACCCCAAGCCACGCCACCGCGGGAGCC
CCACATCGCCGCCACGAGTCGTCTTCCCCGAGCACGGCCG
```

**examle ID**:`17655292:chr1A:2501389:378S202M:580:Res`

**explanation** `original assembly sequence ID:located chromosome:chromosome position:CIGAR information:sequence length:pool name`

**\*\_candiadate_denovo_pfam_anno.txt**

```
seqid   Description    E-value       Model
23558405:chr7B:733811080:14S493M9I1522M:2038:res        NB-ARC NB-ARC domain    2.3e-37       PF00931.22
```

Left to right: sequence ID, function description, E-value, pfam domain ID

**\*\_candiadate_denovo_blast_anno.txt**

```
seqid	hit_db	hit_id	hit_desc	hit_url	hsp_bit_score	hsp_align_len	hsp_identity	hsp_query_from	hsp_query_to	hsp_hit_from	hsp_hit_to
23558405:chr7B:733811080:14S493M9I1522M:2038:res	EM_CDS	AUO29721.1	Triticum urartu powdery mildew resistance protein	https://www.ebi.ac.uk/ena/data/view/AUO29721.1	3514.25	1958	99.8	81	2038	1	1958
```

Left to right: sequence ID, blast database, hit sequence id, hit sequence description, hit sequence ENA url, blast bit score, align length, blast identity, query start position, query end position, hit start position, hit end position