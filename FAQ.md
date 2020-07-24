## Frequently Asked Questions

### Why couldn't MINTIE find my variant?

If you're looking for a specific variant that you know is in your data, and MINTIE doesn't find it, there are a number of possible reasons for this. Some common reasons for this are:

1. _Your variant is not novel_: we use the [CHESS](http://ccb.jhu.edu/chess/) reference, which is a comprehensive set of normal transcription. Make sure to cross-check this reference with your expected novel variant.
2. _Your variant is lowly expressed_: your variant may fail to be assembled, or may be filtered out at the DE step, if it is lowly expressed.
3. _Your variant is present in the controls_: checking the control read alignments in the area of interest may indicate this. Even if only a small number of controls have this variant, it may be missed.
4. _A common variant has obscured your variant of interest_: in rare cases, an assembled contig containing your variant may also contain a proximal common SNP or INDEL. If this variant is also in your controls, reads may be assigned to the variant EC over the reference transcript. In such cases, the variant EC may not be significant and will be filtered out.

To find the exact reason, some digging through the results is required. The first thing to try would be to check your `novel_contigs_info.tsv` file. Your variant may be present but is not marked as a 'variant of interest'. If this is the case, some of the criteria for marking the variant as novel have not been met; looking at the other boolean columns may indicate why this is. If you have ruled out reason 1, MINTIE can be run without the DE step, to get around any potential issues with the controls, see [Running MINTIE without controls](https://github.com/Oshlack/MINTIE/wiki/Run#running-mintie-without-controls).

This output will allow you to check whether the variant was assembled. Open your `aligned_contigs_against_genome.bam` file in IGV, and check the target variant location. If your variant was not assembled, this could be due to low expression. You could also try different kmer sizes, or [a different assembler](https://github.com/Oshlack/MINTIE/wiki/Install#using-other-assemblers).

If your variant _is_ assembled. Note the contig ID (IGV will tell you the read name if you click on the target contig, it should look like `k49_123` if using SOAPdenovotrans). Now check your original (DE enabled) output for why you variant was not found:

1. `ec_tx_table.txt`: check if the last column is 'true' for any records where your contig ID appears. If not, your variant matches the reference. If so, go to step 2.
2. `counts_summary.txt`: check that the last column is 'true' for any fields where your contig appears. If not, your contig was filtered out due to low CPM. If so, go to step 3.
3. `full_edgeR_results.txt`: check that the last two fields are 'true' for any rows containing your contig ID. If not, your contig was either filtered out by FDR significance threshold, or because it was below the logFC threshold. If your contig passed DE, go to step 4.
4. `annotate.log`: check if your contig ID appears. The log file should state a reason why the contig was filtered out.

If none of these steps work, please report an [issue](https://github.com/Oshlack/MINTIE/issues) and we can look into it!
