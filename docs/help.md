taf-salmon 2.14.0-r1 — index transcripts and quantify RNA-seq abundance.

Usage:
  taf-salmon salmon SUBCOMMAND [OPTIONS]
  taf-salmon --help               Wrapper help
  taf-salmon -- --help            Upstream help (taf-salmon -- --version too)
  Include salmon before a subcommand. taf-salmon quant may run another program.

Common tasks:
  taf-salmon salmon index -t transcripts.fa -i salmon_index -k 31 -p 8
  taf-salmon salmon quant -i salmon_index -l A \
    -1 reads_1.fq.gz -2 reads_2.fq.gz -o sample_quant -p 8
  taf-salmon salmon quant -i salmon_index -l A -r reads.fq.gz \
    --geneMap genes.tsv -o single_quant -p 8
  taf-salmon salmon quantmerge --quants sample1_quant sample2_quant \
    --names sample1 sample2 --column TPM -o merged_tpm.tsv

Inputs and compatibility:
  No production data or index is bundled or downloaded. Drop --online.
  index needs FASTA without ; comments. Use -d for decoy names, odd -k 3..31
  and -m 0 (auto) or 1..k-1. Always build in a NEW directory. Even -k 1 can
  remove an old info.json before failing, leaving the index unusable.
  Upgrading from 2.8 or earlier? Rebuild v2. Reuse complete v3 read-only.
  quant accepts indexed reads, -a SAM/BAM or --rad FILE (legacy or v2).
  Pipe to -a /dev/stdin and check the producer. Host FDs may be invisible.
  Transcript -a --errorModel needs -t FASTA and a regular file for two passes.
  Genome -a --annotation ignores --errorModel with a warning. For --seqBias or
  --gcBias here supply --genome FASTA. Supplying only -t fails. Without proper
  pairs GC correction can be skipped. Check gc_bias_correct in meta_info.json.
  Older RAD readers may ignore the single-end prior tag and change results.
  Match versions. Use --fldPolicy prior to override a stored prior on replay.

Options for the current task:
  -l A auto-detects library type. -p sets the mapping and decoding budget.
  --decoder MODE          auto, serial, parallel or parallel=N
  --sketch                pseudoalignment. No clipping or --dovetailTolerance
                          tuning. Use paired selective alignment to tune it.
  --softclip              omit full-length mode. Cost 10, --softclipPenalty 0
                          restores 2.13 scoring for internal clips.
  --fullLengthAlignment   warns and ignores clipping, even --softclipOverhangs
  --geneMap FILE          two-column TSV or GTF/GFF, plain or compressed
  --writeRad FILE         retain new mappings as legacy RAD
  --radScratchDir DIR     writable space for the intermediate RAD
  --skipQuant             no quant.sf. New mappings (also --sketch) keep RAD.
                          With --rad input there is no new RAD.
  --emAccel squarem       optional with default VBEM
  --useEM --emAccel daarem  DAAREM requires plain EM
  --numGibbsSamples N     draws via --posteriorSampler gibbs (default) or nuts
  --gibbsPrior F          draw prior. --seed N sets replicate streams.
  For a zero value, use --incompatPrior 0. A separate -0.0 fails to parse.

Key outputs:
  quant.sf and, with --geneMap, quant.genes.sf. Unmatched transcript IDs
  can appear as gene keys even on exit 0. Check warnings and
  aux_info/genemap_unmatched_txps.json. Fix identifiers and rerun.
  Check aux_info/meta_info.json (including posterior_sampler for draws)
  and logs/salmon_quant.log. Normal success discards its own automatic RAD.

Backend selection and optional external read-only index:
  Docker and Podman use Linux images. Apptainer requires native Linux.
  Use a resolved mount path without spaces and a writable working directory.
  INDEX_ROOT=/opt/taffish/references/salmon/PROJECT/VERSION/index
    TAFFISH_CONTAINER_BACKEND=docker \
    TAFFISH_DOCKER_RUN_ARGS="-v $INDEX_ROOT:/reference:ro" \
      taf-salmon salmon quant -i /reference -l A -r reads.fq.gz -o result
    TAFFISH_CONTAINER_BACKEND=podman \
    TAFFISH_PODMAN_RUN_ARGS="-v $INDEX_ROOT:/reference:ro" \
      taf-salmon salmon quant -i /reference -l A -r reads.fq.gz -o result
    TAFFISH_CONTAINER_BACKEND=apptainer \
    TAFFISH_APPTAINER_RUN_ARGS="--bind $INDEX_ROOT:/reference:ro" \
      taf-salmon salmon quant -i /reference -l A -r reads.fq.gz -o result

Before using results:
  Use fresh directories and separate new regular files. Avoid links.
  quant may delete old tables, replace retained RAD or leave stale metadata.
  Failed gene aggregation or zero mappings can still leave result files.
  --writeSam (--writeMappings, -z) or --writeBam exports unsorted, unindexed
  read mappings. With -g, stdout can mix in gene summaries even on exit 0.
  quantmerge adds a summary to stdout. Both commands can mix data with
  diagnostics on stderr. Neither -q nor redirecting a mixed stream fixes it.
  quantmerge -o guards only selected input tables. Other files can be lost.
  Header-only inputs can yield just a header on success. Check exit status,
  read alignments back and verify matrix keys, columns and values.
  Preserve literal quotes for spaces, e.g. -t '"transcripts with spaces.fa"'.
  Integrated salmon alevin was removed upstream. See the alevin-fry ecosystem.

More help:
  taf-salmon salmon quant --help
  https://combine-lab.github.io/salmon/
  https://github.com/taffish/salmon
