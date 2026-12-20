![OncoJuxta — Tissue and plasma variant scoring](docs/aqua/banner-reads.svg)

![Research build v1.1.0 · Python 3.12.16 · 11 Jupyter notebooks · Research use only](docs/aqua/release.svg)

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#research-status">Research status</a> ·
  <a href="#workflow">Workflow</a> ·
  <a href="#example">Example</a> ·
  <a href="#validation">Validation</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="#references">References</a>
</p>

## Overview

**OncoJuxta** is a computational oncology research project that uses machine learning to investigate the origin of genetic variants in tumor tissue and plasma. Its central question is simple to ask and difficult to answer. **When a variant appears in a sequencing report, what evidence connects it to the tumor?**

*Juxta* means *beside* or *near*. OncoJuxta places observations from different specimens side by side. The aim is to help researchers see which evidence supports a conclusion, what remains uncertain, and how well a prediction holds up in new patients.

**Version 1.1** includes a plasma classification pilot, a paired tissue benchmark, and a framework for evaluating independently labeled cohorts. The [example below](#example) runs with standard Python. The research notebooks, curated training tables, and fitted models are maintained separately from this public overview.

> [!IMPORTANT]
> **Research use only.** OncoJuxta has not been validated for clinical decision-making. It does not diagnose disease, assess clinical actionability, or recommend treatment.

## Why variant origin is difficult

Imagine that a plasma sample contains a variant also seen in the patient’s tumor biopsy. That match supports a connection to the tumor. What if the same variant also appears in white blood cells? What if the white blood cell sample had no coverage at that position?

A single allele frequency or a pass/fail filter can obscure those differences.

| Challenge | Why it matters |
|---|---|
| **Tumor heterogeneity** | A variant may occur in only a subset of tumor cells. Different biopsies can sample different populations. |
| **Tumor purity and copy number** | The proportion of tumor DNA and the number of copies at a locus can change the observed variant allele fraction (VAF). [Loh et al.](https://pubmed.ncbi.nlm.nih.gov/31750888/) |
| **Constitutional variation** | Rare germline variants may be absent from population databases. A population frequency alone cannot establish the origin of an individual observation. |
| **Clonal hematopoiesis** | Blood cell clones can contribute acquired variants to plasma cell-free DNA. Matched white blood cells (WBCs) can help identify that contribution. [Razavi et al.](https://pubmed.ncbi.nlm.nih.gov/31768066/) |
| **Specimen preparation** | Formalin fixation can damage DNA and produce signals resembling real variants. [Do and Dobrovic](https://pubmed.ncbi.nlm.nih.gov/25421801/) |
| **Limited molecular sampling** | Rare variants may be missed when few independent molecules cover a site. Detection performance varies across assays. [Deveson et al.](https://pubmed.ncbi.nlm.nih.gov/33846644/) |

### What does zero mean?

Consider three hypothetical matched normal samples. The tumor observation is identical in each case.

| Tumor alternate reads / depth | Normal alternate reads / depth | What the normal sample contributes |
|---|---|---|
| 18 / 120 | 0 / 400 | Substantial coverage with no observed alternate reads. Detection limits still apply. |
| 18 / 120 | 0 / 4 | Little information about whether the allele is present at low frequency. |
| 18 / 120 | 0 / 0 | No coverage. The normal VAF is undefined. |

OncoJuxta preserves missing evidence and distinguishes zero depth from zero observed alternate reads at a covered site. The examples illustrate a principle, not decision thresholds.

## Research status

| Research question | What v1.1 can do | What remains open |
|---|---|---|
| **Plasma** · Can plasma measurements distinguish two matching patterns? | Train and evaluate a binary model on selected biopsy-matched and WBC-matched variants. | Whether the distinction transfers to independently called variants from other assays. |
| **Tissue** · Which observed calls agree with a reference? | Compare paired exome calls with high-confidence single-nucleotide variants (SNVs) in benchmark regions. | Sensitivity across the full assay and performance in independent patients. |
| **Generalization** · Does the model work on new donors? | Separate donors during development and testing, then check a compatible external cohort for overlapping IDs. | Independent evidence across laboratories, disease groups, and specimen preparations. |

### Specimen configurations

Each row describes the evidence available **when scoring a new sample**. A study may use additional specimens to establish labels during development.

| Mode | Available evidence | Current scope |
|---|---|---|
| `plasma_only` | Plasma cell-free DNA | The pilot uses plasma measurements for prediction. Paired samples provide study labels. |
| `plasma_wbc` | Plasma and matched WBCs | Supports independently labeled paired tables. |
| `tissue_paired` | Tumor and matched normal | Includes a single-background reference benchmark. Separate multi-donor data are needed for training. |
| `tissue_only` | Tumor alone | Supports independently labeled candidates generated without a matched normal. |

For an unpaired study, candidate selection matters. If a paired caller removed variants using the normal sample, deleting the normal columns later cannot bring those variants back. An unpaired evaluation should start with calls made using only evidence available in that setting.

## Workflow

The research software runs on CPU in Python and Jupyter. It accepts candidate variants produced upstream. The analyst chooses the specimen mode and research question before scoring.

![Two v1.1 paths. Labeled plasma or custom cohorts go through model evaluation. Paired tissue reference calls go through a benchmark comparison.](docs/aqua/workflow.svg)

### Software architecture

| Component | Responsibility |
|---|---|
| Input adapters | Read compatible tables or extract allele counts from a normalized, single-caller VCF. |
| Evidence checks | Verify identifiers, genome build, specimen mode, count consistency, and the availability of required measurements. |
| Research models | Compare candidate classifiers for one defined binary target. Calibrate the selected model using separate donors. |
| Evaluation | Compare scores with simple baselines, examine errors and calibration, and test a compatible external cohort. |
| Reporting | Write scored tables, optional VCF annotations, performance summaries, and reproducibility records. |

### Evidence and quality control

The current workflow uses depth, alternate counts, and allele fractions. Paired analyses can also compare observations across the two specimens. Researchers can supply additional measurements, including population frequency, mapping quality, artifact indicators, copy number, tumor purity, or molecular support, when the assay provides them.

**What the software checks.** It rejects inconsistent counts and duplicate donor–allele records. Scoring checks compatibility with the model’s specimen mode, genome build, and expected inputs. The external evaluation checks for shared donor identifiers.

**What the researcher must verify.** Sample identity, appropriate comparator selection, reference alignment, assay compatibility, and donor aliases across studies require independent review. Automated identity checks, contamination estimates, and genome-wide callability reports remain on the roadmap.

## Variant classification

A complete investigation asks three questions. Is the observation technically credible? Where might it have originated? Is there enough information to decide?

The following terms describe the **intended interpretation framework**. The current binary pilot does not emit a six-class diagnosis.

| Term | Interpretation under investigation |
|---|---|
| Tumor-derived somatic | An acquired variant associated with tumor cells. |
| Constitutional or germline | A variant present in the individual’s constitutional genome. |
| Blood-derived | A variant associated with blood cells, potentially including clonal hematopoiesis. A WBC match alone does not establish the cause. |
| Technical artifact | An apparent variant attributable to sample preparation, sequencing, alignment, or another technical process. |
| Uncertain | Evidence is missing, contradictory, or insufficient to resolve origin. |

**Loss of heterozygosity (LOH)** describes a change in allelic state. A constitutional variant can occur in a region affected by LOH, so the roadmap treats allelic state separately from biological origin.

## Inputs and outputs

The research build accepts structured variant tables and compatible Variant Call Format (VCF) files. The table workflow supports tab-separated files and Parquet. A training cohort also needs explicitly reviewed labels and stable donor identifiers.

| Input | Requirements |
|---|---|
| Candidate table | One observation per donor and normalized allele, with genome build, specimen mode, depth, and alternate counts. |
| Paired table | Corresponding comparator counts with missing values preserved. |
| VCF or VCF.GZ | Named samples, normalized biallelic SNVs, and usable primary allele depths in `FORMAT/AD`. |

The VCF adapter skips indels, multiallelic records, and sites lacking usable primary counts. Annotation writes a new VCF, preserves existing filters, and leaves skipped records unscored. If a model requires measurements beyond the available VCF fields, use an enriched table.

| Field | Scored table | Annotated VCF | Meaning |
|---|:---:|:---:|---|
| `OJX_TARGET` | Yes | Yes | The binary question the model was trained to answer. |
| `OJX_SCORE` | Yes | Yes | The calibrated estimate for the positive class of that target. |
| `OJX_MODEL` | Yes | — | The selected estimator name. |

## Example

Suppose an annotated VCF contains the following **synthetic** INFO field.

```text
OJX_TARGET=biopsy_vs_wbc;OJX_SCORE=0.82
```

For this target, a higher score indicates greater resemblance to the biopsy-matched group among the two groups studied. The score does **not** mean that the variant has an 82% chance of being tumor-derived in an unselected patient population.

### Try it with Python

This small example reads the two annotations together. Run it in a Python console or Jupyter cell. It needs no package installation, model files, or patient data.

```python
info = "OJX_TARGET=biopsy_vs_wbc;OJX_SCORE=0.82"
fields = dict(item.split("=", 1) for item in info.split(";") if "=" in item)

target = fields["OJX_TARGET"]
score = float(fields["OJX_SCORE"])
print(f"{target} | positive-class estimate {score:.0%}")
```

Expected output

```text
biopsy_vs_wbc | positive-class estimate 82%
```

This example reads an existing prediction. Generating predictions requires a compatible fitted model and the corresponding research software.

## Validation

OncoJuxta evaluates two properties separately. **Ranking** asks whether the model tends to place positive examples above negative ones. **Calibration** asks whether the observed positive fraction agrees with the scores assigned to comparable examples.

![Donors are separated into training, calibration and held-out testing groups. An independent cohort is reserved for assessing generalization.](docs/aqua/validation.svg)

| Evaluation | What to look for |
|---|---|
| Average precision and ROC AUC | Does the ranking improve over a simple allele-fraction baseline on the same candidates? |
| Brier score and calibration curves | Do the estimated probabilities agree with observations better than a constant prediction based on training prevalence? |
| Precision, sensitivity, specificity, and F1 | At a prespecified operating point, which errors become more or less frequent? |
| Donor-level resampling | How much does the estimated ranking difference vary when the mix of patients changes? |
| Independent validation | Do the findings persist with a separate cohort, compatible labels, and a different laboratory or assay? |

### What has been tested?

**Software checks.** Seven offline tests passed on Linux with Python 3.12.16. The checks cover synthetic runs in all four modes, input validation, model reloads, cohort joins, simulated downloads, workbook parsing, reference intervals, and VCF annotation.

**Scientific evidence.** The plasma pilot asks a restricted question about two study-defined groups. The tissue benchmark measures agreement among observed calls in a single biological background. A call absent from the reference set is not automatically an artifact. Measuring sensitivity also requires counting reference variants the upstream caller missed within the assay’s callable territory.

No cross-assay performance claim or clinical operating threshold is established here. Software tests and biological validation answer different questions.

### Explainability and uncertainty

The research workflow reports how much ranking performance changes when one input is shuffled across evaluation examples. This **permutation importance** describes model behavior across a cohort. It cannot tell a researcher why a particular variant received its score.

Planned work includes individual explanations, flags for evidence outside the validated setting, and explicit reasons for deferring a classification. A useful review should distinguish sparse coverage from strong but conflicting observations.

## Deployment and privacy

Version 1.1 runs locally. Researchers can review results without sending them to a hosted inference service. Retrieving public study files requires network access. The public documentation contains no patient records, model weights, or credentials.

A future hybrid deployment could retain raw sequencing files locally and use a private service for model scoring. Derived genomic measurements may still be sensitive. Any such deployment would require clear disclosure of the fields transmitted and institution-specific review. An on-premises option is also under consideration.

## Roadmap

**Available in the v1.1 research build**

- [x] Offline synthetic demonstration and reproducible experiment records
- [x] Plasma-only classification pilot and paired tissue reference benchmark
- [x] Donor-separated model evaluation, calibration, and error review
- [x] Compatible table scoring and biallelic SNV annotation

**Next research priorities**

- [ ] Evaluate independent multi-donor cohorts across assays, tumor purities, and specimen preparations.
- [ ] Check sample identity, contamination, and coverage across paired specimens.
- [ ] Reconcile calls from multiple tools and extend support to insertions and deletions.
- [ ] Evaluate independently reviewed evidence for tumor, constitutional, blood-derived, and technical origins.
- [ ] Explain individual scores and identify cases where the available evidence cannot resolve origin.

### Longitudinal tissue and plasma analysis

A future patient-level view would place tissue biopsies and serial plasma samples on the same timeline. For each variant, it would show the observed allele fraction alongside coverage and assay context. A key goal is to distinguish an apparent disappearance from a follow-up sample that lacked enough evidence to assess the site.

### Agent-assisted investigation

A planned assistant would help researchers query results, investigate discrepancies, and turn an analysis into a reproducible notebook. A researcher might ask, *Which apparent tissue–plasma disagreements occur at sites with poor plasma coverage?* The assistant would report the records and analysis steps behind its answer. The scoring model would remain responsible for predictions.

Both capabilities are planned for future research.

## References

These publications provide scientific context and describe reference resources. They do not validate OncoJuxta.

1. [Razavi et al. · Sources of plasma cell-free DNA variants](https://pubmed.ncbi.nlm.nih.gov/31768066/). *Nature Medicine*, 2019. Matched plasma, tumor, and blood cell evidence.
2. [SEQC2 · Community reference samples and somatic call sets](https://www.nature.com/articles/s41587-021-00993-6). *Nature Biotechnology*, 2021. Paired reference materials and benchmarking regions.
3. [Deveson et al. · Analytical validity of circulating tumor DNA sequencing assays](https://pubmed.ncbi.nlm.nih.gov/33846644/). *Nature Biotechnology*, 2021. Assay performance at low allele fractions.
4. [Loh et al. · All-FIT and tumor purity estimation](https://pubmed.ncbi.nlm.nih.gov/31750888/). *Bioinformatics*, 2020. Relationships among allele fractions, copy number, and tumor purity.
5. [Do and Dobrovic · Sequence artifacts in formalin-fixed tissues](https://pubmed.ncbi.nlm.nih.gov/25421801/). *Clinical Chemistry*, 2015. DNA damage and artifact mechanisms.

## Feedback and license

Feedback on research questions, assay compatibility, and ambiguous findings is welcome. Use synthetic examples in public discussions. Please keep patient identifiers, sequencing files, and sensitive genomic information private.

A software license has not yet been announced. Referenced studies and datasets retain their respective access and reuse terms.
