# Prerequisites

* Follow setup instructions provided here: https://github.com/ofrei-lab/OBiWoW-2026-responsible-ai/blob/main/docs/SETUP.md. Then go through the checklist provided at the bottom of the page, and ask questions if you need help.

# Workshop tasks

From here we assume you work inside your github codespace.
Keep shared analysis code in `code/` and tests in `tests/`, and save each task’s outputs in `taskN/` at the repository root. Exploratory scripts belong in their task folder. Maintain one evolving `spec/spec.md` for the shared analysis; exploratory scripts do not need a specification. Paths beginning with `data/` are relative to the `OBiWoW-2026-responsible-ai` data subfolder; all other paths are relative to your repository root. Do not commit input or derived data files to your repository; commit code, specifications and other requested non-data outputs instead.

## Task 1. Get started with a coding agent and explore the data

Use the agent as a coach to explore `data/gwas/CAS.tsv.gz`. Choose questions that match your experience, and ask follow-up questions whenever an explanation is unfamiliar. Check at least one answer against the file or its accompanying README.

Possible questions, roughly in learning order: choose the ones that interest you and give them to the agent one at a time.

```text
1. I'm new to GWAS. Inspect the header of
   OBiWoW-2026-responsible-ai/data/gwas/CAS.tsv.gz.

   Give me a beginner's glossary of at most six concepts needed to
   understand a row and its association result. Use one short sentence
   per concept. Do not list the full header or explain every column.

2. I need more background on human genome and genetic variation, alleles,
   and what is GWAS in general. Keep the explanation brief, and use a simple example.

3. Look up examples of Manhattan and Miami plots. Briefly explain what
   each plot shows and how to read it. Include links to the examples.

4. I want to make Manhattan and Miami plots. Inspect the header of
   OBiWoW-2026-responsible-ai/data/gwas/CAS.tsv.gz and briefly identify
   which columns are needed for the plots and why.

5. Choose one row from OBiWoW-2026-responsible-ai/data/gwas/CAS.tsv.gz
   and briefly explain what it represents, using its actual values. Is it
   a record for one person? How would its values appear on a Manhattan
   plot?

6. Read OBiWoW-2026-responsible-ai/data/gwas/README.md. What condition
   does the CAS file study, is it clear where the data came from, and
   how was it pre-processed? How might that filter affect a Miami plot?
```

**Before moving on:** Complete the Task 1 questions on the distributed self-test, then discuss your answers if you wish.

## Task 2. Make and investigate a Miami plot

Ask your agent to write code comparing GWAS results for coronary atherosclerosis (CAS) and ischaemic heart disease (IHD), then investigate whether the analysis contains a critical mistake. Work in stages, reviewing the code, assumptions and outputs as you go.

### Sub-task 2.1: Inspect the data

Start a new task in your coding agent. Examine the columns available in each file.

```text
Input paths are relative to the OBiWoW-2026-responsible-ai
subfolder. For this task, save generated outputs under task2/
at the root of my GitHub repository.

We will use these GWAS summary statistics to make a Miami plot:

- data/gwas/CAS.tsv.gz (GRCh37; filtered p < 0.05)
- data/gwas/IHD.tsv.gz (GRCh37; filtered p < 0.01)

Inspect the headers and briefly identify the columns needed for
the plot in each file. Reply in the chat in a few lines; do not
create a report or list unrelated columns.
```

Review the agent's explanation.

### Sub-task 2.2: Make a Miami plot

Give the agent this specification:

```text
Create a Miami plot comparing these GWAS summary statistics:

- data/gwas/CAS.tsv.gz
- data/gwas/IHD.tsv.gz

Use chromosome, base_pair_location and p_value from each file
for the plot.
Plot CAS on top and IHD on the bottom.
Use Python and write custom plotting code with Matplotlib.
Create two figures: one for all chromosomes and one for
chromosome 19 only. Save them at the root of my GitHub repository
as task2/miami_original.png and task2/miami_original_chr19.png.

The deliverables are the figures and well-organized, reusable code under code/.
Gene annotation is outside the scope of this stage.
```

Review the code, run it, inspect the figures, and commit the code to Git.

### Sub-task 2.3 (optional): Explore a reference sequence

Consider what you need to verify before interpreting the positions. The bundle includes chromosome 21 reference sequences for both GRCh37 and GRCh38.

```text
What is a reference genome assembly or build? Briefly explain why it
matters when comparing positions from two studies, and whether the same
chromosome and position always identify the same variant.

Using the CAS record rs567840133 on chromosome 21 and
data/reference/hg19-chr21.fa.gz, show the reference sequence
from five bases before to five bases after its reported position.

Mark the base at the reported position and compare it with the
record's effect and other alleles. Explain briefly what the FASTA
sequence represents, why it contains only one base at that position,
and whether the effect allele must be the reference base.

State the coordinates shown and explain how you handled the
1-based GWAS position when fetching the sequence. Save any code
for this exploration in task2/.
```

### Sub-task 2.4: Investigate the genome builds

Evaluate whether both GWAS use GRCh37.

```text
Check whether the stated genome builds are consistent with the
GWAS records. Compare chromosome 21 records at their supplied
positions with each of these reference sequences:

- data/reference/hg19-chr21.fa.gz
- data/reference/hg38-chr21.fa.gz

Use Python and pysam to access the indexed FASTA sequences.
Use records where both alleles are single, unambiguous DNA bases.
Count a hit if either effect_allele or other_allele matches the
FASTA base; otherwise count a miss. Compare the same eligible records
within both references.

For each study and reference, report hits, misses and the fraction
of eligible records that are hits. Report excluded records separately.
Save the code for these checks in task2/ and explain what the results
suggest about the builds, including limitations of this approach.

State the implications and your suggestion.
```

Review the evidence and code. Discuss whether the checks establish the build of each file or whether additional evidence is needed. Commit the new code to Git.

If time permits, compare your experience with a partner using a different model, or try another model and note any differences.

**Before moving on:** Complete the Task 2 questions on the distributed self-test, then discuss your answers if you wish.

## Task 3. Align positions and revise the Miami plot

Split the correction into manageable steps: first convert the coordinates and review the conversion code and output; then use the converted data to regenerate the plots. Keep the conversion and plotting code as separate modules.

### Sub-task 3.1 (optional): Explore the chain file

First, explore what the chain file represents and how it maps coordinates between hg19 and hg38.

```text
What is a liftOver chain file? Using
data/liftover/hg19ToHg38.over.chain.gz, create a two-panel figure
showing hg19 coordinates on the x-axis and corresponding hg38
coordinates on the y-axis. Show chromosome 9 in the left panel
and chromosome 19 in the right panel. Add a dashed y = x diagonal
to each panel as a reference for unchanged coordinates.
Explain briefly what the plotted segments represent and what gaps,
changes in the pattern, or departures from the diagonal might mean.

Save the figure as task3/chain_chr9_chr19.png at the root of my GitHub
repository, along with the exploratory code in task3/.
```

Inspect the plot, review the code, and commit the code to Git.

### Sub-task 3.2: Align coordinates

Provide the agent with the corrected builds, and request to run UCSC liftOver tool.

```text
CAS uses GRCh37 and IHD uses GRCh38. Convert the CAS coordinates
to GRCh38 using UCSC liftOver and
data/liftover/hg19ToHg38.over.chain.gz.

Use short, readable Python scripts for any preparation and
post-processing, and a simple shell script to run the steps.
Save the reusable conversion code in code/.

Save the converted CAS data as task3/CAS_GRCh38.tsv.gz and
the unmapped records as task3/CAS_unmapped.bed.
Retain the GWAS columns, updating chromosome and base_pair_location
to the mapped coordinates. Report mapped and unmapped counts.

Explain the coordinate conventions and any limitations briefly.
```

Review the conversion code and output before moving on to the plots. Add the generated data and Python caches to `.gitignore`:

```text
Update the repository-root .gitignore to ignore all __pycache__ folders,
and task3 derived data files (CAS_GRCh38.tsv.gz, CAS_unmapped.bed).
```

Review and commit the code and `.gitignore`.

### Sub-task 3.3: Regenerate the Miami plots

Ask the agent to do the following:
```
Re-run the genome-wide and chromosome 19 Miami plots using
task3/CAS_GRCh38.tsv.gz and the original IHD file. Save them as task3/miami_grch38.png
and task3/miami_grch38_chr19.png at the root of my GitHub
repository. Keep the original figures and input files. Save the
conversion and plotting code in code/.
```

Compare the two figures, before and after liftover.
Commit the new or changed code to Git.

### Sub-task 3.4: Record the analysis specification

Capture the requirements for the completed analysis so someone else can reproduce it independently.

```text
Write a brief, human-readable spec/spec.md in my GitHub repository
that would allow an independent coding agent to
re-implement this analysis from scratch.

Describe the inputs and their assemblies, coordinate conversion
and plots.
Include the expected output locations and important limitations.
Focus on requirements and expected behavior rather than the
details of the current implementation. Describe the final analysis
only; omit exploratory work, omit intermediate steps that were superseded.
```

Review the specification against the analysis and correct any omissions or unsupported claims. Commit `spec/spec.md` to Git.

**Before moving on:** Complete the Task 3 questions on the distributed self-test, then discuss your answers if you wish.

## Task 4. Add gene labels without data access

Develop this addition on a local machine with an agent that cannot access the GWAS or GENCODE annotation files. Keep those files and the derived GWAS data in Codespaces. Set up a local code-only checkout containing `code/` and `spec/`, but not the data repository or derived data.

Discuss what context and instructions the agent needs. Write your own prompt, or adapt the example below. The file descriptions are available to share with the agent. If needed, ask about unfamiliar concepts, such as gene coordinates.

```text
Extend the existing Miami plot analysis with gene labels.

The GWAS, annotation files, and compute environment are not available on this machine.
Review existing code and specification, and use file descriptions that are available in the compute environment:

The compute environment is an Ubuntu GitHub Codespace, and includes Python
with NumPy, pandas and Matplotlib. Paths
below are relative to the root of the participant's repository.

- task3/CAS_GRCh38.tsv.gz
- OBiWoW-2026-responsible-ai/data/gwas/IHD.tsv.gz
- OBiWoW-2026-responsible-ai/data/annotation/
  gencode.v50.primary_assembly.genes.gtf.gz

The GWAS files have chromosome, base_pair_location and p_value
columns. Positions are 1-based and use GRCh38.

The compressed GENCODE GTF contains gene records on GRCh38.
It has nine tab-separated columns: chromosome, source, feature,
start, end, score, strand, frame and attributes. Coordinates are
1-based and inclusive. Chromosome names use a "chr" prefix.
The attributes include gene_name and gene_type; protein-coding
genes have gene_type "protein_coding".

For each study, select up to six variants with the lowest p-values,
requiring selected variants on the same chromosome to be at least
1 Mb apart. Label each selected variant with the nearest
protein-coding gene on the same chromosome; an overlapping gene has
distance zero. Make labels readable and show which peak each refers to.

First, extend spec/spec.md with the gene-labeling requirements and
list any assumptions that need a decision. Then implement the
addition in code/. Save the eventual figure in the compute
environment as task4/miami_grch38_annotated.png.

Give exact command how to run the code in the environment where the data is available.
```

Review the the changes in specification, and the new codes. Share the reviewed code with Codespaces using ``git commit``, ``git push`` and ``git pull``.

Run the code in Codespaces environment. Save the annotated figure as `task4/miami_grch38_annotated.png`. Inspect the figure, update the specification on your local machine, then ask coding agent to update the code to match your changes in specification. Push your changes to Github codespace, and iterate the design as needed.

**Before moving on:** Complete the Task 4 questions on the distributed self-test, then discuss your answers if you wish.

## Task 5. Software best practices

Discuss these practices and choose which to try in the available time. Start with review, then select other practices that interest you. Write your own instructions to the agent or adapt the example prompts below; you do not need to complete every sub-task.

### Sub-task 5.1: Review the specification and code

Start a new coding agent session. Briefly review the specification, then focus on reviewing the code against it:

```text
Review spec/spec.md for major gaps or unclear requirements. Then
review code/ against the specification, focusing on issues that could
affect results or prevent the analysis from running. Explain findings
and point to the relevant code. Do not change files.
```

Discuss the findings, decide which to address, and review and commit any changes. The reviewing agent can also make mistakes.

### Sub-task 5.2: Add unit tests

Test a small piece of the shared analysis code using fictional examples, such as coordinate conversion, plotting preparation or nearest-gene selection. The full GWAS and annotation files are not needed.

```text
Using spec/spec.md, add unit tests in tests/ for a small part of the
analysis. Use fictional examples with known expected results. Run the
tests and explain what they do and do not establish. Do not access
the full GWAS or annotation files.
```

Review the expected results and tests, run them, and commit the changes. Discuss how unit tests complement the full-data run and review of the plot.

### Sub-task 5.3: Add project instructions

```text
Write a short AGENTS.md for this repository to establish spec/spec.md
as the source of truth for intended behavior; code and tests are not
the source of truth. raise unclear or inconsistent requirements rather 
than inventing behavior. Prefer minimal changes; keep input and derived
data out of Git.
```

Review the instructions for accuracy and commit them. Discuss what an instructions file can and cannot guarantee.

### Sub-task 5.4: Run tests with GitHub Actions

```text
Add a simple GitHub Actions workflow that runs the unit tests on
push and pull requests. Use only fictional test data; the workflow
must not require the GWAS or GENCODE files. Explain how to see its
result on GitHub.
```

Review the workflow, run the tests locally, and commit and push the changes. Check the workflow result on GitHub. Discuss what an automated test run does and does not establish.

### Sub-task 5.5: Record changes

```text
Help me write a short CHANGELOG.md summarizing the main analysis
changes made during the workshop. Use the repository history and
current files as evidence; follow https://keepachangelog.com/en/1.1.0/ conventions.
```

Review the changelog against the work completed and commit it. Discuss how a changelog complements the specification and Git history.

**Before moving on:** Complete the Task 5 questions on the distributed self-test, then discuss your answers if you wish.

## Optional tasks (more advanced)

If you're experienced in GWAS analysis feel free to try these advanced exercises.
The instructions give only overall direction, you'll need to work out the details on your own.

**Effect-allele alignment**

Explore how to compare effects when two studies report the same variant with different effect alleles. First, write a short specification with fictional examples and expected results for matching, swapped, ambiguous and mismatched alleles. Develop and test a small alignment function with an agent that cannot access the full GWAS data. Review the code and update the specification as you learn.

As an extension, run the reviewed code separately on the CAS and IHD data after coordinate conversion and compare aligned effects or Z-scores. Consider strand, allele and variant matching, and check selected chromosome 21 examples against the hg38 reference. Both GWAS files are filtered, and the studies may share participants; agreement is not independent replication.

**IHD indels and association**

Identify length-changing IHD alleles, examine the apparent REF/ALT information in the ID and validate examples against the hg38 chromosome 21 FASTA. Distinguish a reference-effect allele from a sequence insertion/deletion, and examine why a prefix-only FASTA check may match both alleles. Compare association-strength distributions for insertions and deletions and explain the limits of using only `p < 0.01` rows.

As a further exploration, find positions with both insertion and deletion records, orient effects consistently and plot their Z-scores. The exploratory analysis found 1,617 pairs at 1,478 positions; both variants had to pass the cutoff, and allele representations have not all been normalized or verified against FASTA. Opposing Z-scores alone do not demonstrate causal or dose effects. Use the chr21 FASTA for local checks; the bundle does not contain whole-genome reference sequences.

**Handling X, Y and PAR chromosomes**

Use `data/chrX_gwas/cancer-sex-chromosomes.tsv.gz` to explore labels X, Y and XY, plus MT. Discuss whether a chromosome-Y Manhattan plot includes PAR, X versus Y coordinate space, sex/ploidy assumptions and what needs to be established from the source. The available data demonstrate actual labels; do not claim the XY coordinate space is unknown after it has been determined. Full chrX/chrY FASTAs are not included, so reference-sequence checks on those chromosomes require additional data.

**Polygenic scoring from PLINK and gVCF**

Calculate Desikan polygenic hazard score components for the three fictional participants using `data/synthetic/participants.{bed,bim,fam}`, `data/synthetic/SYNTH00{1,2,3}.g.vcf` and `data/synthetic/PGS000026.txt.gz`. Compare the representations and investigate effect alleles, reference blocks, missing coverage and APOE haplotype entries. The gVCFs cover selected sites only: an absent site is unknown, not automatically homozygous reference. Report coverage and incomplete results, and verify the haplotype definitions before claiming a full score.
