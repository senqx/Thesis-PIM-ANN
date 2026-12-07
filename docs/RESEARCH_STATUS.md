# Research status and evidence policy

This repository is an active research workspace. It is not a frozen software
release, and its current thesis direction, hypotheses and experimental design
may change as new evidence is collected.

The purpose of this note is to make the status of claims and artifacts easier
to interpret without requiring premature consolidation or deletion.

## How to describe research status

Use these labels in research notes, experiment READMEs and planning documents
when the distinction is useful:

- **Established** — directly supported by completed, documented evidence within
  the stated experimental scope. Include the relevant artifact, method and
  limitations; do not imply broader validation than was performed.
- **Under investigation** — an active question, hypothesis, replication,
  measurement or analysis for which the evidence is not yet sufficient.
- **Proposed** — a possible method, experiment or research direction that has
  not yet been evaluated. A proposal is not a result or a commitment.
- **Historical** — an earlier plan, implementation, result or interpretation
  retained to preserve the research record. It may have been superseded.

These labels describe the status of a particular claim or activity, not the
quality of a person or the permanent status of an entire directory. A document
may contain material in more than one category. Prefer a dated note or a local
status label over silently rewriting an old record to make it appear current.

## Preserve the research record

Unless there is a clear reason and an independently recoverable copy:

1. Do not delete raw measurements, inputs, outputs, logs, failed runs or
   intermediate artifacts merely because a later experiment supersedes them.
2. Do not overwrite historical results with corrected results. Store the
   correction separately and explain which values, assumptions or conclusions
   it changes.
3. Keep generated evidence distinguishable from scripts that regenerate it.
   Record inputs, configuration, tool versions and hashes where practical.
4. Preserve negative results and unsuccessful hypotheses. They are part of the
   evidence and help explain why the research changed direction.
5. Avoid rewriting Git history or squashing away the provenance of research
   changes. Prefer additive commits and explicit correction records.
6. Before any cleanup that removes or relocates evidence, verify that the
   material is redundant, identify its replacement, and retain a recoverable
   copy or history.

A tidy directory is less important than a trustworthy, traceable record.

## Adding or correcting an experiment

For each meaningful new study, record enough information for another reader to
understand what was tested and what the result does—and does not—establish:

- the research question and hypothesis;
- workload/input provenance and any transformations;
- hardware, simulator, compiler and software versions;
- configurations, constraints, baselines and exclusions;
- what was measured, what was modelled and what was assumed;
- correctness checks and reproduction commands;
- raw or retained evidence, derived outputs and analysis scripts;
- limitations, unexpected outcomes and changes from earlier methodology.

When correcting an earlier result, keep the original artifact identifiable.
Explain the reason for the correction, the affected outputs and whether the
interpretation changes. Do not make a post hoc correction look like part of a
previously frozen protocol.

## Evolving the research direction

The current thesis and its completed experiments are one stage of a broader
investigation. Future work may extend, narrow or replace the present direction.
Possible ideas should remain explicitly proposed until supported by a protocol
and evidence. Do not treat a roadmap as a promise that every stage will be
completed.

Likewise, a completed result remains valid only within its documented scope.
New evidence may refine its interpretation without invalidating the historical
record.

## When to do the final cleanup

Large-scale consolidation, archival decisions, release preparation and final
thesis/repository presentation should happen when the research direction and
required evidence are stable—not simply because the repository looks untidy.
Until then, favor small, reviewable and reversible maintenance changes.
