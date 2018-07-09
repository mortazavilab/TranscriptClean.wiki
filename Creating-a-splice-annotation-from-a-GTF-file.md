TranscriptClean was originally designed to perform noncanonical splice junction correction using high-confidence splice junctions derived from mapping short reads to the genome with STAR. However, if you prefer to use splice junctions from a GTF formatted annotation such as GENCODE, you can use our accessory script, get_SJs_from_gtf.py, to convert your GTF to the splice junction file format required by TranscriptClean using this command:
```
python accessory_scripts/get_SJs_from_gtf.py --f /path/to/favorite_annotation.gtf \
                                             --g /path/to/reference_genome.fa \
                                             --o spliceJns.txt
```