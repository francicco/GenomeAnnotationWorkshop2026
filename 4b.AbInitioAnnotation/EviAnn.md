# Annotate Coding and Long non-Coding Genes using with EviAnn

EviAnn uses RNA alignments and protein homology to build gene models, it won't predict loci, meaning that signal (genes and isoforms) not present in the RNA-seq data or in protein homology will not be annotated.

## 1. Get the inputs

We already set the species variables from [workshop setup](../0.VariableSetting.md) and complete the [short-read and Iso-Seq mapping lesson](../1.Mapping/1.MappingStep.md). Now, start in the species directory (`$DIR`), where the mapping lesson wrote the two sorted BAMs. Use the supplied chromosome FASTA (`$CHR`) and the workshop's plain protein FASTA (`$SWISSPROTDB.fasta`). EviAnn also accepts protein evidence from related species prepared by the instructor. [EviAnn input guide](https://github.com/alekseyzimin/EviAnn_release/blob/v2.0.8/README.md#usage)

```bash
WORKSHOPDIR=$PWD
EVRUN="$WORKSHOPDIR/EviAnn.$SPECIES.$CHRNAME"
EVSHORT="$WORKSHOPDIR/$SPECIES.RNA.$CHRNAME.Aligned.sortedByCoord.out.bam"
EVLONG="$WORKSHOPDIR/$SPECIES.lonrRNA.$CHRNAME.sortedByCoord.out.bam"
PROTEINS="$SWISSPROTDB.fasta"
```

We can check if environmental variables are set correctly
```bash
ls -lh "$CHR" "$EVSHORT" "$EVLONG" "$PROTEINS"
samtools dict "$CHR"
samtools idxstats "$EVSHORT"
samtools idxstats "$EVLONG"
```

Check that the FASTA and both BAMs list `$TARGETCHR` with the same sequence length. The BAMs should each have mapped reads on that chromosome. Keep input paths free of spaces because the EviAnn evidence list uses spaces to separate fields.

## 2. Run EviAnn

Use EviAnn v2.0.8 in the workshop Linux environment. Use a compute node on a shared cluster. If you are preparing the environment, install the [Bioconda package](https://bioconda.github.io/recipes/eviann/README.html) with `micromamba create -n eviann -c conda-forge -c bioconda --strict-channel-priority eviann=2.0.8` and activate it with `micromamba activate eviann`.

Create a new run directory. Add one line to `reads.txt` for the merged Illumina BAM (`bam`) and one for the merged PacBio Iso-Seq BAM (`bam_isoseq`). Each line uses the absolute BAM path. The mapping lesson pools libraries within each read type for this exercise. [EviAnn evidence list format](https://github.com/alekseyzimin/EviAnn_release/blob/v2.0.8/README.md#usage)

```bash
mkdir "$EVRUN" && cd "$EVRUN"
cp "$CHR" genome.fasta
printf '%s bam\n%s bam_isoseq\n' "$EVSHORT" "$EVLONG" > reads.txt
cat reads.txt

eviann.sh --version
eviann.sh -t "$THREADS" -g genome.fasta -r reads.txt -p "$PROTEINS" \
  > eviann.log 2>&1
```

The genome copy gives the output files a predictable name. If you change the evidence, use a new `EVRUN` directory for the next run. EviAnn reuses intermediate files in its working directory.

## 3. Find the annotation

EviAnn writes a GFF3, a predicted protein FASTA and a transcript FASTA. Check that all three files are nonempty and count the gene features in the annotation. This count describes the whole EviAnn GFF3, which can also include noncoding genes and processed pseudogenes. [EviAnn output guide](https://github.com/alekseyzimin/EviAnn_release/blob/v2.0.8/README.md#interpreting-the-output)

```bash
EVIANNGFF="$EVRUN/genome.fasta.pseudo_label.gff"
export EVIANNGFF

ls -lh "$EVIANNGFF" genome.fasta.proteins.fasta genome.fasta.transcripts.fasta
awk -F '\t' '$3 == "gene" { n++ } END { print n+0, "gene features" }' "$EVIANNGFF"
```

## 4. Compare with the reference

From the EviAnn run directory, use the workshop BUSCO and Mikado tools to evaluate the predictions. `$ANNREF` points to the chromosome reference annotation. Use the same odb12 lineage release for the EviAnn proteins and the reference proteins. A chromosome 1 annotation is expected to contain only a subset of the lineage markers.

```bash
compleasm protein -p genome.fasta.proteins.fasta \
  -l "$BUSCODB" --odb odb12 -L "$DATADIR/mb_downloads" \
  -t "$THREADS" -o "run_eviann.aa.$BUSCODB"
cat "run_eviann.aa.$BUSCODB/summary.txt"
```

```bash
mikado compare -r "$ANNREF" -p "$EVIANNGFF" -o EviAnnVsRef
```

If you have a BRAKER annotation for the same chromosome, run `mikado compare` again with `-r "$BRAKERGTF" -o EviAnnVsBraker` to measure agreement. Compare coding models separately when interpreting gene prediction accuracy. Keep `$EVIANNGFF` for the optional [Mikado consensus exercise](../6.Consensus/ConsensusAnnotationMikado.md).

```bash
cd "$WORKSHOPDIR"
```

