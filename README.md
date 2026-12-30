# Salmon

Salmon estimates transcript abundance from RNA-seq reads or alignments.

> If you use TAFFISH in your research, please [cite the TAFFISH paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `salmon` · `2.14.0-r1` · [Upstream](https://combine-lab.github.io/salmon/) · [TAFFISH Hub](https://taffish.github.io/en/apps/salmon/2.14.0-r1/)

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**Salmon 2.14.0** exposes one command, `salmon`. Pass actions such as `index` or `quant` after `salmon`. Supply your own reference or compatible index.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install salmon 2.14.0-r1
```

## Quick Start

Use an existing Salmon index in `index/` and paired FASTQ files. Choose a new `quant/` directory.

```sh
taf-salmon-v2.14.0-r1 salmon quant -i index -l A -1 r1.fq.gz -2 r2.fq.gz -o quant -p 8
```

Read the transcript estimates in `quant/quant.sf`.

## Usage

<details>
<summary>Upgrading to 2.14</summary>

The index format is unchanged from 2.13. Complete v3 indexes from 2.9 onward
can be reused read-only. The deprecated `--online` path is removed: drop the
flag. `--deterministic` remains an accepted no-op; the default is deterministic.
For alignment error scoring, use `--errorModel -t transcripts.fa` with a regular
SAM/BAM file. Training reads it twice and rejects a pipe even with `-t`.
Ordinary `-a` input supports SAM/BAM FIFOs and detects format by content.

#### Result and option changes

- `--numGibbsSamples N` requests posterior draws. Gibbs remains the default
  (one draw per 16 rounds). Select `--posteriorSampler nuts` for the blocked
  No-U-Turn sampler (one per sweep). Override either interval with
  `--thinningFactor`. Both engines report `samp_type` as `gibbs`.
  Inspect `posterior_sampler` for the engine, prior, chain lengths and diagnostics.
  Use chain boundaries when evaluating draws. Check dropped classes and NUTS
  diagnostics before interpreting results.
- `--gibbsPrior F` sets a positive, finite prior per transcript for sampling,
  independently of the point estimate. Values at or above 2^53 are rejected.
  NUTS needs a flat prior of at least 0.05 or a length-scaled base
  `--vbPrior` of at least 0.5. Check the resolved prior, especially with EM
  or `--perNucleotidePrior`. Use `--seed N` for posterior or bootstrap runs.
  Zero retains the fixed seeds. Look for `replicate_seed` in the metadata.
- For single-end `-a`, including genome projection, explicit `--fldMean` or
  `--fldSD` can now change placement weights and estimates. New RAD files
  record this choice in `se_prior_explicit`. Replay uses the recorded prior
  even if you repeat the flags. Supply `--fldPolicy prior` with the new values
  to replace it. For old RAD files without the tag, replay without either
  flag keeps the previous behavior. Supplying the flags can change estimates.
  Older readers can silently ignore the tag and change results. Keep the
  writer and reader versions together, including when reproducing older runs.
  New RAD files store lengths of 65,535 or more as 65,534 to avoid the
  missing-length sentinel.
- `--softclip` now costs 10 per clip within a reference by default. Use
  `--softclipPenalty 0` with it for the 2.13 scoring behavior. Both clipping
  modes remain off by default. `--softclipOverhangs` alone only clips bases
  past a transcript end for free. A penalty without `--softclip` has no effect.
  `--fullLengthAlignment` can succeed with a warning while ignoring both
  clipping modes and the penalty. Omit it to clip during selective alignment.
  Clipping also has no effect with `--sketch`, `-a` or `--rad`.
- Transcript alignment `-a --errorModel` now fails without `-t`. For genome
  projection, use name-grouped alignments with `-a` and the matching
  `--annotation`. Projection warns and ignores `--errorModel`. Projected
  `--seqBias` or `--gcBias` requires the corresponding `--genome FASTA`.
  A transcript FASTA via `-t` alone fails here. For transcript alignments
  those corrections instead need `-t`. If Salmon observes no proper paired
  fragment, it can still finish with a warning and skip GC correction.
  Check `gc_bias_correct` in `aux_info/meta_info.json` before using the result.
- The sketch summary now says `pseudo`. Mapping-only target counts reflect
  the rows written. Paired `--sketch` silently ignores `--dovetailTolerance`.
  Its fragment-length lower bound is −32 by default. With `--allowDovetail`,
  it uses the negative of the longer read length. Use paired selective
  alignment without `--allowDovetail` to set a tolerance.
- When zero is intended, write e.g. `--incompatPrior 0`. A separate
  `-0.0` token is rejected as an argument here. The single token
  `--incompatPrior=-0.0` parsed and gave the same test table as ordinary zero.

#### Reruns and partial files

- `quant` can remove both abundance tables before discovering a bad input.
  A regular run discards its new automatic RAD and preserves an older retained
  one. With `--keepRad`, `--skipQuant` or explicit output paths, a successful
  mapping step can replace a file even if a later step fails.
- Table and JSON files are staged individually. Metadata or optional files
  from earlier runs may survive. A failed gene aggregation can leave a complete
  transcript table and metadata. Zero mapped fragments can also leave files.
  Require exit status zero and verify the requested outputs.
- With `quant --geneMap`, an unmatched transcript keeps its own ID as a
  gene key. Even a complete mismatch can return 0 with a full-looking
  `quant.genes.sf`. A fallback ID can coincide with a real gene key. Read
  the warnings and `aux_info/genemap_unmatched_txps.json` and verify the
  keys against the intended annotation. Fix the join and rerun in a fresh
  directory. Save the diagnostic first if reusing a directory, since a
  fully matched aggregation removes the previous list.
- SAM and BAM writes can follow a symlink or FIFO and can be partial on
  failure. `quantmerge` writes directly and can leave a partial matrix.
  It checks for self-overwrite of the selected `quant.sf` files (or
  `quant.genes.sf` under `--genes`). Other files, including the other
  table or a gene map, can be overwritten. Empty or header-only inputs
  can yield just a header with exit 0. Inspect input rows before merging.
  Remove staging files only after checking ownership and writer termination.

#### Changes carried forward from 2.13

- Bootstrap replicates use randomly initialized plain EM and component-wise
  convergence. Replicates can differ from 2.12; requesting them does not change
  the point estimates in `quant.sf`. The hidden compatibility option
  `--legacyBootstraps` restores the former replicate method.
- Plain `--useEM` with the global rule now runs at least 100 iterations.
  `--stopRule global|projected` selects the ordinary solver's stopping rule;
  accelerators use their own rule and warn that this option has no effect.
- `--perNucleotidePrior` without `--vbPrior` now defaults to `1e-5`, not `0.01`.
  An explicit `--vbPrior` is honored. These are scientific inference choices.
- `--meta` honors an explicit `--rangeFactorizationBins`; without one it uses 0.
- `--writeUnmappedNames` now includes orphan and decoy outcomes (`u`, `d`, `m1`,
  `m2`, `m12`). It does not change abundance estimates.
- FASTA lines beginning with `;` are rejected rather than silently interpreted
  as sequence. Prepare an approved comment-free FASTA before indexing.
- `--posBias` alone no longer requires `-t` for alignment/RAD input; sequence/GC
  bias and alignment error scoring still have their own sequence requirements.

Versions 2.12 and earlier also changed mapping and inference behavior. Record
versions, priors and options; packaging tests do not validate a research analysis.
Upstream still documents limits: `--skipQuant -l A` counts all placed fragments
before library-type filtering; `--posBias` does not supply a per-fragment
positional weight; failures late in index construction can leave work files.
See the fixed-version release notes for the complete result changes and limits.

#### Migrating older indexes

**Do not overwrite your old index.** Salmon 2.9 changed to index format v3 (SSHash 6); the current release refuses 2.8/v2 and earlier. Rebuild from the original FASTA, decoys and index settings in a new directory. Reuse only complete compatible indexes; do not edit `info.json` to bypass a format check.

- [2.9](https://github.com/COMBINE-lab/salmon/releases/tag/v2.9.0) introduced reproducible indexes and per-group VBEM convergence. [2.10](https://github.com/COMBINE-lab/salmon/releases/tag/v2.10.0) also uses ambiguous concordant pairs for the fragment-length distribution.
- [2.11](https://github.com/COMBINE-lab/salmon/releases/tag/v2.11.0) packs the reference for selective alignment, accepts read/FASTA FIFOs, and reports truncated FASTQ as an error.
- Missing decoy names, invalid k/minimizer/quant values, and ambiguous quantmerge sample names are rejected. For SAM/BAM input, group mates by read name; unmapped records count toward the mapping-rate denominator.
- Use **fresh output directories**. A failed rerun can remove old result tables. Zero input/mapped fragments exit nonzero even if diagnostic outputs exist. Check the command status before consuming `quant.sf`.
- The four principal operations are index, read/alignment/RAD quantification, quantmerge and diagnostic mapping. Salmon reads both legacy and piscem RAD v2; its own writer emits legacy RAD. DAAREM requires plain EM; default VBEM supports SQUAREM.

Not bundled: production reads/references, generic pretrained models, aligners,
`piscem`, `alevin-fry`, `simpleaf`, `oarfish`, or a GUI environment. Integrated
`salmon alevin` was removed upstream and gives a migration message. These separate
tools are not hidden runtime dependencies of this Salmon CLI.

GUI discovery checked the release workspace, CLI features, official installation,
documentation and linked companion tools. There is no Salmon GUI/server, viewer
extra or plugin entrypoint. The Astro website is documentation, not a local
analysis UI. No display, browser, ports or service lifecycle are needed.

</details>

<details>
<summary>Installation and Usage</summary>

Install a published version with `taf update` then `taf install salmon`.
Run from a directory containing your inputs:

```sh
taf-salmon --help
taf-salmon -- --help
taf-salmon -- --version
taf-salmon salmon index -t transcripts.fa -d decoys.txt -i index -k 31 -p 8
taf-salmon salmon quant -i index -l A -1 r1.fq.gz -2 r2.fq.gz -o quant -p 8
taf-salmon salmon quant -i index -l A -r reads.fq.gz --geneMap genes.tsv -o quant-se
taf-salmon salmon quant -i index -l A -r reads.fq.gz --sketch -o quant-sketch
taf-salmon salmon quant -i index -l A -r reads.fq.gz --useEM --emAccel daarem -o quant-em
taf-salmon salmon quant --rad mappings.rad --fldPolicy prior --fldMean 250 --fldSD 25 -o quant-rad
taf-salmon salmon quantmerge --quants sample1 sample2 --names s1 s2 --column TPM -o merged.tsv
```

Omit `-d` without a decoy-name list. Reference, decoys, library type, priors,
mapping mode, bias correction and inference method are scientific choices.
`--writeRad FILE` retains mappings; `--writeBam FILE`/`--writeSam FILE` exports
unsorted, unindexed mappings. Sorting/indexing requires a downstream tool.

`quant --skipQuant` skips estimation, gene aggregation and sampling. It writes
no new `quant.sf`. Omit `--skipQuant` to estimate abundance.

Use a fresh output directory (`-o`) for each run. With `--skipQuant`, Salmon
keeps new mappings there by default, even when `--radScratchDir` is set.

| Input | Default RAD in the output directory |
| --- | --- |
| Reads (including single or paired `--sketch`) | `intermediate_mappings.rad` |
| Transcriptome alignments (`-a`) | `intermediate_alignments.rad` |
| Genome alignments projected with `-a` and `--annotation` | `genome_projected.rad` |

For these inputs, `--writeRad FILE` overrides the default path. Choose a new,
separate regular file. With an existing `--rad` input, Salmon writes no new
RAD, even if you supply `--writeRad`.

Replay only the RAD produced by the current run. With the default paths,
neither alignment mode creates `intermediate_mappings.rad`. Trying to replay
that file in a fresh output directory fails. In a reused directory, that
name may still point to an older RAD. Replay can then succeed with estimates
for the wrong sample.

For single or paired sketch mapping, inspect `mapping_type` in
`aux_info/meta_info.json` for `pseudo` and verify the saved RAD by replay.
Choose the appropriate library type for your data.

```sh
taf-salmon salmon quant -i index -l U -r reads.fq --sketch --skipQuant -p 1 -o sketch-se
taf-salmon salmon quant -i index -l IU -1 r1.fq.gz -2 r2.fq.gz --sketch --skipQuant -p 1 -o sketch-pe
taf-salmon salmon quant --rad sketch-se/intermediate_mappings.rad -p 1 -o replay-se
taf-salmon salmon quant --rad sketch-pe/intermediate_mappings.rad -p 1 -o replay-pe
```

`-p` is the shared mapping/decoding budget. Compression is content-detected for
gzip/BGZF, bzip2, xz and zstd. `--decoder auto|serial|parallel|parallel=N` and
`--threadPolicy FILE` control decoding; plain/non-seekable inputs use serial decoding.

#### Feeding stdin or a container FIFO

When the backend forwards stdin, connect one producer and explicitly give
Salmon `/dev/stdin` as the input path. For example, in Bash with a complete
query-name-grouped SAM (including its header) and a fresh output directory,

```bash
set -o pipefail
cat transcript.sam | taf-salmon salmon quant -a /dev/stdin -l U -p 1 -o aligned-stdin
```

Check both processes. Supplying a pathname alone does not connect stdin.
Single-stream tests also covered `index -t /dev/stdin`, `quant -r /dev/stdin`,
`quant -a /dev/stdin --annotation genes.gtf` and `debug-map -r /dev/stdin`.
Keep the remaining inputs accessible by path. For transcript error-model
training, save the alignments to a regular file and pass `-t` as well.

A host shell's process substitution (for example `<(gzip -dc reads.fq.gz)`) is not reliably visible inside a container. Save this as `stream.sh` alongside `reads.fq.gz` and a compatible `index/`, then run **`taf-salmon bash stream.sh`** with any backend. The FIFO uses private scratch and the script checks the producer status.

If Apptainer inherits a host-only `TMPDIR`, `mktemp` can fail before Salmon
starts. Use a writable path visible in the container or unset `TMPDIR` for
this invocation.

```bash
#!/usr/bin/env bash
set -eu
scratch=$(mktemp -d)
producer=
cleanup() {
  if [ -n "$producer" ]; then kill "$producer" 2>/dev/null || :; wait "$producer" 2>/dev/null || :; fi
  rm -f -- "$scratch/reads"; rmdir -- "$scratch"
}
trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM
mkfifo "$scratch/reads"
gzip -dc reads.fq.gz > "$scratch/reads" & producer=$!
salmon quant -i index -l A -r "$scratch/reads" -o streamed -p 1
wait "$producer"
producer=
```

An input cut exactly between two complete records is indistinguishable from an intentionally shorter stream; check producer status too.

For alignment input, use the same in-container producer/FIFO pattern with
`salmon quant -a "$scratch/alignment" -l A -o aligned -p 1`; send the complete
SAM/BAM including its header. Do not use `--errorModel` with a FIFO.

</details>

### Command Mode and Paths

Prefer `taf-salmon salmon quant ...`, not `taf-salmon quant ...`: the first
non-option argument denotes a container executable. Wrapper `--help`/`--version`
differ from upstream `-- --help`/`-- --version`. Current TAFFISH reconstructs a
shell line; preserve literal quoting for spaces:

```sh
taf-salmon salmon index -t '"transcripts with spaces.fa"' -i '"index with spaces"' -k 31
taf-salmon salmon quant -i '"index with spaces"' -l A -r '"sample 1.fq.gz"' -o '"result 1"'
```

### References and Administrator-Prepared Indexes

Reference FASTA/annotations/decoys and indexes derived from them are **project
inputs and derived artifacts**. The versioned source exposes no reference/model
downloader, catalog, alias lookup or remote fallback, and defines no downloadable
Salmon reference family. An app-specific catalog installer, automatic discovery
or override/disable helper is therefore N/A, not merely omitted because users
choose an organism. Acquisition/license/provenance belong to the reference project.

A team can prepare an approved index once and share it read-only. Suggested roots:
`~/.local/share/taffish/references/salmon/PROJECT/VERSION/index`,
`/usr/local/share/taffish/references/salmon/PROJECT/VERSION/index`, or
`/opt/taffish/references/salmon/PROJECT/VERSION/index`. Build in new writable staging;
verify `info.json`, every index member and representative quantification before
promoting the complete directory. Record input SHA256, Salmon version, options,
resource license and member hashes; a directory alone is not a complete index.

Administrators manage ownership, with traversable 0755 directories and readable
0644 ordinary files. Users need no index write permission. Do not change shared
permissions during analysis. Software BSD licensing does not grant rights to
third-party references; site sharing follows reference terms. This app performs
no automatic sudo/system installation or scientific reference selection.

Set `INDEX_ROOT=/opt/taffish/references/salmon/PROJECT/VERSION/index` for an index
outside the working directory:

| Backend | Installed-wrapper command |
| --- | --- |
| Docker | `TAFFISH_CONTAINER_BACKEND=docker TAFFISH_DOCKER_RUN_ARGS="-v $INDEX_ROOT:/reference:ro" taf-salmon salmon quant -i /reference -l A -r reads.fq.gz -o result` |
| Podman | `TAFFISH_CONTAINER_BACKEND=podman TAFFISH_PODMAN_RUN_ARGS="-v $INDEX_ROOT:/reference:ro" taf-salmon salmon quant -i /reference -l A -r reads.fq.gz -o result` |
| Apptainer | `TAFFISH_CONTAINER_BACKEND=apptainer TAFFISH_APPTAINER_RUN_ARGS="--bind $INDEX_ROOT:/reference:ro" taf-salmon salmon quant -i /reference -l A -r reads.fq.gz -o result` |

Use resolved physical mount roots without spaces. `-i` selects the index explicitly;
scratch/output stays writable in the workdir. A project-local index inside the
ordinary workdir is the simplest alternative. Missing/incompatible indexes fail.

### TAFFISH help

```sh
taf-salmon-v2.14.0-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/salmon/2.14.0-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Protect your inputs and check the results

These are behaviors of the upstream Salmon CLI. A zero exit status alone
does not establish that an export is readable or that a gene join succeeded.

- **Build each index in a new directory.** Choose an odd `-k` from 3 through
  31. Set `-m 0` for automatic minimizer selection or choose 1 through k−1.
  With the default minimizer or explicit `-m 0`, `index -k 1` passes the first
  check, then fails in SSHash. By then a rebuild can have removed the previous
  `info.json`, leaving partial files and an unreadable index. Keep the old
  index read-only. Verify a fresh build by loading it before switching.
- **Give each output its own new regular file.** Use a fresh, private results
  directory. Keep named files separate from inputs, each other, `aux_info`,
  `logs` and `libParams`. Check resolved paths and avoid links, shared scratch
  names and concurrent writers. Do not route exports through stdout or stderr.
- **Check both status and content.** Read the whole mapping file, compare
  the expected keys and counts, and check diagnostics and current metadata.
  A successful run with a header-only matrix or transcript IDs in a gene table
  can pass a file-existence check.

#### Why a redirected export can be corrupt

| Command and destination | What can happen even on exit 0 |
| --- | --- |
| `quant` on reads, SAM via `--writeSam` (aliases `--writeMappings`, `-z`) or BAM via `--writeBam`, sent to stdout with successful `--geneMap` (`-g`) aggregation | Salmon appends a text summary to the mapping bytes. The captured SAM and BAM both failed to reload with `quant -a`. A single stream without aggregation was readable in the test. |
| The same mapping options sent to stderr | Routine diagnostics can mix with mappings even without `-g`. |
| `quantmerge --output` (`-o`) sent to stdout, or to stderr with missing entries | A completion line on stdout or a missing-value warning on stderr can become an extra matrix row. |

This includes `/dev/stdout`, `/dev/stderr`, their `/dev/fd/1`, `/dev/fd/2`
and `/proc/self/fd/1`, `/proc/self/fd/2` aliases, and links resolving to those
streams inside the container. Shell redirection saves the mixed bytes.
`--quiet` (`-q`) does not suppress the stdout summaries. A literal `-` may
name a file. Use a distinct ordinary pathname for each export and capture
the logs separately. A mixed file should be regenerated from intact inputs.

For example, with compatible single-end reads and a two-column gene map,
write the SAM and the reports separately. Then make an independent read pass
through the SAM. Use `--writeBam mapped.bam` and `-a mapped.bam` for BAM
instead. The two export options are mutually exclusive.

```sh
taf-salmon salmon quant -i index -l U -r reads.fq -p 1 -g genes.tsv --writeSam mapped.sam -o report
taf-salmon salmon quant -a mapped.sam -l U -p 1 -o readback
```

Check the header, record count and the readback diagnostics. The second
command tests readability. Its estimates need not reproduce read mapping.
For a merged table, check the `Name` header, sample order, column count,
target keys and values against the chosen input tables, including expected
missing values (default `NA`).

### Inputs, Outputs and Runtime Writes

- Index: transcript FASTA and optional decoy list. Quant: matching index and reads,
  transcript alignments, genome alignments/annotation, or RAD; optional gene map.
- `quant.sf`: transcript table; `quant.genes.sf`: gene table with `--geneMap`.
  `aux_info/meta_info.json`: processed/mapped fragments and inference metadata;
  `logs/salmon_quant.log`: run log. `quantmerge -o` writes the merged matrix.
- Index construction writes its output and scratch (`--sshashTmpDir` if supplied).
  Quant writes output and intermediate RAD. Use `--radScratchDir` for writable
  space. Ordinary runs discard their own temporary RAD. See the mapping-only
  and replay examples above for the two `--skipQuant` cases.
- References/prepared indexes remain read-only. No analysis writes `/opt/salmon`.
  `--no-version-check`/its historical environment variable are no-ops: Salmon 2
  makes no version-check network call. Missing inputs fail, not download.

## Technical Details

Release: [v2.14.0-r1](https://github.com/taffish/salmon/tree/v2.14.0-r1) · [Package manifest](https://github.com/taffish/salmon/blob/95c7ee37bdacc03ef9c168e558c48e8bdd5a004c/taffish.toml) · Image: `ghcr.io/taffish/salmon:2.14.0-r1`

<details>
<summary>Package overview</summary>

`salmon` packages Salmon **2.14.0-r1** for TAFFISH: a CPU CLI for transcript-level
RNA-seq quantification. The thin wrapper preserves upstream commands and options.

</details>

<details>
<summary>What This App Packages</summary>

- Command: `taf-salmon`; tool app with automatic command mode.
- Official [v2.14.0](https://github.com/COMBINE-lab/salmon/releases/tag/v2.14.0),
  commit `fffc6dcf5a3d810b3f7e21bc90d170f91fa39ce9`.
- Native Linux amd64 and arm64 official binaries; no emulation or algorithm patches.
- `salmon-cli-x86_64-unknown-linux-gnu.tar.xz` SHA256:
  `4e44c7b5b486215ed4c5534a7710eed1f06ce87dd817a732e4d148db639155f9`.
- `salmon-cli-aarch64-unknown-linux-gnu.tar.xz` SHA256:
  `844948b350c27c9ead4ab6e398519bbf6d5c2bc1721ff71ca0c10544b4ab6627`.
- Digest-pinned Debian 13, GNU runtime libraries, CA certificates and `procps`.
  Binary, upstream README/license and source identity are retained under `/opt/salmon`.
- A tiny synthetic RAD v2 fixture for packaging checks; no production reference data.

Each asset SHA is verified; version, commit, asset and target architecture are
recorded. Build-time checks are limited to executable/version and provenance. Help, dynamic links, indexing, inference and numerical checks run at runtime.

</details>

<details>
<summary>Backend Validation</summary>

Both declared platforms are native: `linux/amd64` and `linux/arm64`. No emulation,
GPU/device/port/network option is intrinsic. Apptainer requires native Linux, not
macOS. Optional read-only reference mounts are site/run policy.

Docker and Podman run the same native OCI image on each declared platform. On Linux, Apptainer uses a read-only SIF converted from the amd64 candidate. The ordinary CLI needs neither a display nor a port. A site-provided index is read-only; the work directory and per-run scratch are writable. Current release validation and sizes belong in the release notes, not in the installed help.

</details>

<details>
<summary>Testing and Boundaries</summary>

Independent offline smoke covers version/provenance/help, libraries, tiny indexes,
old/future index rejection, single/paired/gzip/gene-map quantification, deterministic
parallel workers, sketch, merge, alignment strandedness, genome projection,
SQUAREM, DAAREM+EM and VBEM rejection, BAM/SAM, repeated legacy RAD inference,
actual RAD v2 and mapping-only cleanup. Each mode uses unique private scratch and
emits stage/exit/log tails on failure; the immutable RAD fixture is never modified.
The 2.12 regressions also cover removed online inference, SAM/BAM FIFO and
misleading suffixes, self-input protection, truncated diagnostic input, mapping-only
sampling metadata, single-end GC fallback and thread-independent Gibbs draws.
The 2.13 checks cover bootstrap repeatability, unchanged point estimates, EM
stopping rules, explicit/default nucleotide priors, metagenomic bins, positional
bias without transcript FASTA, and rejection of FASTA comment lines.
The 2.14 smoke checks both sampler records, binary replicate lengths, point
estimates and automatic RAD preservation across successful and failed reruns.

Direct manifest probes, Docker/Podman read-only-root probes, actual read-only SIF,
and generated-wrapper binds are separate layers. Tiny packaging tests do not prove
production reference installation, biological accuracy, the full upstream test
suite or cross-architecture bitwise reproducibility.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: BSD-3-Clause.

TAFFISH packaging: Apache-2.0. Upstream Salmon and the adapted synthetic test
construction: BSD-3-Clause; original release LICENSE/README remain in the image.
References retain their own licenses. Cite Patro et al. (2017), Nature Methods,
DOI `10.1038/nmeth.4197`, PMID `28263959`, and record the exact Salmon version.

See [upstream documentation](https://combine-lab.github.io/salmon/) and the
[migration guide](https://github.com/COMBINE-lab/salmon/blob/v2.14.0/MIGRATION.md).

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
