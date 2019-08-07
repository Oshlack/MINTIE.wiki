***

**Mac users:** please note that running MINTIE on Mac OS X is not currently supported. This is due to the incompatibility of SOAPdenovo-trans with OS X. Future releases will allow support for other assemblers and thus Mac compatibility will be supported in the future.

***

## Installation

Before downloading and running the installation script, please ensure you have [R v3.2+](https://www.r-project.org/) and [Python 3.7+](https://www.python.org/downloads/) installed. We recommend that Python 3 is installed via [Anaconda](https://www.anaconda.com/distribution/).

Now clone the git repository and run the installation script:

```
git clone git@github.com:Oshlack/MINTIE.git
cd MINTIE
chmod u+x install_linux64.sh
./install_linux64.sh
```

Some software may need to be installed manually if the automated installer fails.

The following R dependencies must be installed manually.

```
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("edgeR")

install.packages("data.table")
install.packages("dplyr")
install.packages("seqinr")
```

If the installation has succeeded, the generated `tools.groovy` file will look similar to this:

```
// Path to tools used by the MINTIE pipeline
bpipe="<basedir>/MINTIE/tools/bin/bpipe"
fastuniq="<basedir>/MINTIE/tools/bin/fastuniq"
dedupe="<basedir>/MINTIE/tools/bin/dedupe"
trimmomatic="<basedir>/MINTIE/tools/bin/trimmomatic"
fasta_formatter="<basedir>/MINTIE/tools/bin/fasta_formatter"
samtools="<basedir>/MINTIE/tools/bin/samtools"
bedtools="<basedir>/MINTIE/tools/bin/bedtools"
soapdenovotrans="<basedir>/MINTIE/tools/bin/soapdenovotrans"
salmon="<basedir>/MINTIE/tools/bin/salmon"
hisat="<basedir>/MINTIE/tools/bin/hisat"
gmap="<basedir>/MINTIE/tools/bin/gmap"
R="/usr/bin/R"
python=“python"
```

Please ensure all variables have a correct path if experiencing issues with running the tool. Note that `gmap_build` is expected to be under the same directory as `gmap`.

### References ###

You can quickly set up the references required if you're running hg38:

```
./setup_references_hg38.sh
```

In case you are running a different reference, you will manually have to create a `references.groovy` file in the MINTIE base directory with the following variables:

```
// Path to references used by the MINTIE pipeline
gmap_refdir="<basedir>/MINTIE/ref/"
genome_fasta="<basedir>/MINTIE/ref/Homo_sapiens.GRCh38.dna_sm.primary_assembly.fa"
trans_fasta="<basedir>/MINTIE/ref/Homo_sapiens.GRCh38.cdna.all.fa"
tx_annotation="<basedir>/MINTIE/ref/chess2.2.gtf"
ann_info="<basedir>/MINTIE/ref/chess2.2.info"
gmap_refdir="<basedir>/MINTIE/ref"
gmap_genome="gmap_genome"<basedir>/
```

Make sure all paths are correct in this file. Aside from downloaded references, MINTIE needs to set up a specific exon reference, so go ahead and run this script in the MINTIE directory (this script is run automatically when running `./setup_references_hg38.sh`:

```
python util/make_exon_reference.py ref/chess2.2.gtf
```

If not running the reference script, you will have to build a gmap reference of the genome fasta like so:

```
tools/bin/gmap_build -s chrom -k 15 -d gmap_genome -D ref ref/Homo_sapiens.GRCh38.dna_sm.primary_assembly.fa
```
