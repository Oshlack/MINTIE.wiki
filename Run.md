## Testing MINTIE

Example data is also included to quickly test whether the pipeline is functioning correctly. This data contains one case and one control sample, where each case has 4 cryptic variants per simulation category (simulations will be detailed on the wiki in the near future). Run this from the MINTIE directory:

```
test/run_test.sh
```

MINTIE should run through all stages to completion, which should take <5 minutes for these data. The outputs will be under `allvars-case` and `allvars-case_collated`.

## Running MINTIE on real data ##

Make the following directories in the directory under which you will run MINTIE:

```
mkdir -p cases
mkdir -p controls
```

Either copy or symlink your desired fastq files into the respective directories for your case and control samples (note that you can rename files in your symlinks, in case you need to change file names to have a consistent mask). 

Cases are your cancer samples in which you want to identify cryptic variants, and the controls are the samples you are testing against. Ideally, controls will be benign tissue of the same type as the tumour primary--however, as in blood-based cancers where normal of the same tissue type is difficult to acquire, remission samples, or tumours from other samples (ideally the same cancer type) can be used. More controls means more power, so aim for at least 5 but ideally more controls (20 is a good number). 

Make sure your fastq files match the pattern found in your `params.txt` file: 

```
-p fastqCaseFormat=cases/%_R*.fastq.gz
-p fastqControlFormat=controls/%_R*.fastq.gz
```

The above is the default and indicates the directories of cases and controls, and that the fastq files are in `<sample>_R*.fastq.gz` format, where the `*` refers to the paired read number (i.e. R1 and R2). 

MINTIE uses [bpipe](https://github.com/ssadedin/bpipe). Please see documentation for bpipe under [http://docs.bpipe.org/](http://docs.bpipe.org/) for more information. 

You should double-check the parameters in the `params.txt` file, and adjust as needed. You can also copy this file and create a custom parameters file (make sure to use `bpipe run @<your param file>` in this case). If you are running MINTIE on a cluster, also check the `bpipe.config` file and check that the executor, queue, processor and memory settings are set according to your preferences. If certain modules are required, make sure these are specified for loading in the config file (`modules="salmon R etc..."`).

Now make a shell script like the following:

```
#!/bin/sh

cases=`ls cases/*fastq.gz`
controls=`ls controls/*fastq.gz`

@<MINTIE_PATH>/tools/bin/bpipe run @<MINTIE_PATH>/params.txt <MINTIE_PATH>/MINTIE.groovy $cases $controls
```

Cases are run on a 1 vs. all specified controls basis. Several cases can be specified and they will be run in parallel. Be careful when running >5 simultaneous cases as bpipe might start throwing errors about too many open files. 


Users might like to separate the pipeline into two parts: detection and visualisation. As the visualisation part is more time-consuming and aligns all the controls to the supertranscipt, you may want to analyse the results for significant contigs, then visualise only the samples you care about. Reducing the number of controls that you run the visualisation with is also a really good idea.

```
@<MINTIE_PATH>/tools/bin/bpipe run -u make_super_supertranscript @<MINTIE_PATH>/params.txt <MINTIE_PATH>/MINTIE.groovy $cases $controls
```

Running the above in place of the run step will run everything for cases up to collating and visualising the results. Once you've done this, you can run without the `-u make_super_supertranscript` (and fewer controls) to finish up the pipeline.

