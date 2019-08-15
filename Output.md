# Interpreting MINTIE's output

MINTIE's output will be further refined in future releases. Currently, the files of interest up to the `make_super_supertranscript` step will be:

* \<sample\>/novel_contigs.vcf
* \<sample\>/novel_contigs.bam
* \<sample\>/novel_contig_info.tsv

These files contain the list of refined novel cryptic variants. The VCF and BAM files can be loaded into IGV using the same reference that MINTIE was run in. See the [VCF output](https://github.com/Oshlack/MINTIE/wiki/VCF-output) page for details of how we implement this format. The `tsv` file contains the following fields.

* contig_id: contig name from _de novo_ assembly
* variant_id: an assigned variant ID (matches the VCF file)
* partner_id: fusions and junctions will have two coordinates and thus two variants
* pos1/pos2: respective positions of the variants
* varsize: size of the variant on the genome
* cpos: position on the contig where the variant occurs
* contig_varsize: variant size on the contig
* contig_len: length of the contig (sequence length)
* contig_cigar: the contig's genome mapping CIGAR string (may have two strings in the case of hard-clips)
* variant_type: MINTIE's classification of the variant type. See [VCF output](https://github.com/Oshlack/MINTIE/wiki/VCF-output)
* overlapping_genes: any genes that the contig overlaps, if separated by colons, this indicates the gene(s) overlapped by each hard-clipped segment
* large_varsize: whether the variant size passes the min_clip threshold (default 30)
* is_contig_spliced: whether the contig is spliced in any way (contains gaps)
* spliced_exon: whether this is an novel/extended exon variant with a matching junction
* overlaps_exon: whether this variant overlaps any reference exon
* overlaps_gene: whether this variant overlaps any reference gene
* valid_motif: whether the variant has a valid splice motif
* variant_of_interest: whether the variant is considered to be interesting based on its features (full details to come)

# Collated output

When running the MINTIE pipeline to completion, the full results will be under:

`<sample1>_<sample2>...<sampleN>_collated/results/<sample*>_results.tsv`

Where the sample names indicate the case samples. This step keeps only variants of interest, and also attaches DE information such as the PValue, FDR, ECs associated with the variant and read counts for cases and controls. In the case of multiple ECs matching one variant, we take the minimum PValue/FDR and maximum read counts. We also add a few extra fields:

* expected_ST_alignment: the SuperTranscript reference to which we expect the contig to align to
* real_ST_alignment: which SuperTranscript reference where the contig actually aligns
* crossing_reads: (comma separated) number of reads crossing each junction on the expected SuperTranscript reference (this currently doesn't work with fusions)
* junctions: junctions considered for above counts (coordinates based ont he SuperTranscript reference)
* score: how likely the variant is to be real and interesting from 0 to 1. Takes into account expression and variant type.

## Scoring

Scoring is a bit experimental currently. Variant type contributes 40% of the score and is weighted as follows:

* 1: fusions, insertions, deletions
* 0.7: unknown TSVs
* 0.5: novel exons, novel exon junctions
* 0.25: retained introns
* 0.2: partial novel junctions, extended exons
* 0.1: unknown splice junctions

Expression score comprises 60% of the total score and is based on p value, logFC, reads in the control and case samples. The p value and logFC scores are based on the fraction of the logged sample value divided by the top pvalue/logFC observed across all variants. The case read score is simply the total case reads over the max case reads observed across other variants, and the control score is the inverse of that same measure in the control reads. Check the function `add_score` in `annotate/post_process.py` for exact details.

## Visualisation

Contigs containing cryptic variants can be visualised using IGV. MINTIE creates a variant [SuperTranscript](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-017-1284-1) (ST) for each novel contig, inserting any new variants into the reference ST. To load these, load the following as a reference genome in IGV:

`<sample1>_<sample2>...<sampleN>_collated/supersupertranscript.fasta`

Under the `alignment` sub-folder, you will find these files (load them into IGV):

* `<sample>_hisatAligned.bam`: reads aligned to the variant STs
* `<sample>_novel_contigs_st_aligned.bam`: contigs aligned to the variant STs

Back in your sample folder, you will also need to load these files:

* `<sample>/<sample>_blocks_supertranscript.bed`: mark merged exonic regions (number may not necessarily be the reference exon number)
* `<sample>/<sample>_genes_supertranscript.bed`: mark where the gene would sit on the ST reference.

You can use the `expected_ST_alignment` and `real_ST_alignment` fields in your results files to check each ST of interest. 