# Interpreting MINTIE's output

When running the main MINTIE pipeline to completion, the final results for a given sample will be under:

`<sample>/<sample>_results.tsv`

The following files will also be of interest for loading into [IGV](http://software.broadinstitute.org/software/igv/):

* \<sample\>/novel_contigs.vcf
* \<sample\>/novel_contigs.bam

See the [VCF output](https://github.com/Oshlack/MINTIE/wiki/VCF-output) page for details of how we implement this format. The `tsv` file contains the following fields.

The results text file shows a list of all variants of interest, and includes a VAF estimate and information from the equivalence class DE analysis.

Output fields are:

* chr[1-2], pos[1-2], strand[1-2]: position information for ends 1 and 2 for the given variant.
* variant_type: MINTIE's estimated classification of the variant type. See [VCF output](https://github.com/Oshlack/MINTIE/wiki/VCF-output).
* overlapping_genes: any genes that the contig overlaps, if separated by colons, this indicates the gene(s) overlapped by each hard-clipped segment.
* sample: sample this variant belongs to.
* variant_id: an assigned variant ID (matches the VCF file).
* partner_id: fusions and junctions will have two coordinates and thus two variants.
* VAF: a rough variant allele estimate. See [VAF](https://github.com/Oshlack/MINTIE/wiki/Output#VAF).
* vars_in_contig: the number of variants found on the aligned contig.
* varsize: size of the variant on the genome.
* contig_varsize: variant size on the contig.
* cpos: position on the contig where the variant occurs.
* large_varsize: whether the variant size passes the min_clip threshold (default 30).
* is_contig_spliced: whether the contig is spliced in any way (contains gaps).
* spliced_exon: whether this is an novel/extended exon variant with a matching junction.
* overlaps_exon: whether this variant overlaps any reference exon.
* overlaps_gene: whether this variant overlaps any reference gene.
* valid_motif: whether the variant has a valid splice motif. Some variants will not be tested (e.g. TSVs or splice variants at known boundaries).
* logFC: maximum log fold change of the EC(s) associated with this variant vs. controls.
* Pvalue: minimum p value of the EC(s) associated with this variant vs. controls.
* FDR: corrected p value.
* TPM: length-corrected transcript-per-million estimate for the variant contig.
* mean_WT_TPM: mean length-corrected transcript-per-million estimate all wild-type genes associated with this EC.
* ec_names: unique names of all equivalence classes associated with this variant contig.
* n_contigs_in_ec: number of _de novo_ assembled contigs in the given equivalence class.
* case_reads: total counts for all ECs associated with the contig in the case sample.
* controls_total_reads: total read counts for all ECs associated with the contig in the control samples.
* contig_id: contig name from _de novo_ assembly.
* unique_contig_ID: for the visualisation output (see below), this will be the ID of the modified SuperTranscipt for this variant contig.
* contig_len: length of the contig (sequence length).
* contig_cigar: the contig's genome mapping CIGAR string (may have two strings in the case of hard-clips).

## VAF

The variant allele frequency (VAF) measures the proportion of supporting reads for the variant, over the total reads. A true VAF calculation is difficult to obtain without aligning reads to the genome. We therefore calculate an approximate VAF using Salmon's transcript quantification output. We obtain transcripts-per-million (TPM) estimates of the variant contig, as well as the mean TPM of all wild-type (WT) genes associated with all ECs associated with the given contig. TPMs are obtained from [tximport](https://doi.org/10.12688/f1000research.7563.2). The VAF calculation is then simply the contig TPM, divided by the contig TPM plus the mean WT TPM. Keep in mind that this is a rough estimate of the VAF, and will not be highly accurate.

## Visualisation

**NOTE: this refers to running MINTIE using the experimental visualisation step. Please see [Visualisation](https://github.com/Oshlack/MINTIE/wiki/Run#Visualisation).**

Contigs containing cryptic variants can be visualised using IGV. MINTIE creates a variant [SuperTranscript](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-017-1284-1) (ST) for each novel contig, inserting any new variants into the reference ST. To load these, load the following as a reference genome in IGV:

`<sample1>_<sample2>...<sampleN>_collated/supersupertranscript.fasta`

Under the `alignment` sub-folder, you will find these files (load them into IGV):

* `<sample>_hisatAligned.bam`: reads aligned to the variant STs
* `<sample>_novel_contigs_st_aligned.bam`: contigs aligned to the variant STs

Back in your sample folder, you will also need to load these files:

* `<sample>/<sample>_blocks_supertranscript.bed`: mark merged exonic regions (number may not necessarily be the reference exon number)
* `<sample>/<sample>_genes_supertranscript.bed`: mark where the gene would sit on the ST reference.

You can use the `expected_ST_alignment` and `real_ST_alignment` fields in your results files to check each ST of interest.
