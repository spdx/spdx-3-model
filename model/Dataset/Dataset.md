SPDX-License-Identifier: Community-Spec-1.0

# Dataset

## Summary

The Dataset profile provides additional metadata, based on Software profile,
that is useful for datasets.

## Description

The Dataset namespace defines concepts related to dataset, including its
preparation process, its characteristics, and its access methods.

The Dataset profile uses Relationship Types from the Core profile to connect
datasets to their sources, uses, and terms. In the lists below, the
relationship goes from the first Element named to the second.

*Composition*

- contains: Describes the relationship from a dataset to its parts, such as
  files, or smaller datasets for the training and test splits.
- hasMetadata: Describes the relationship from a dataset to its metadata, such
  as a file of column descriptions.
- hasDocumentation: Describes the relationship from a dataset to its
  documentation, such as a datasheet or a data card.

If each split is a DatasetPackage, a model can be `trainedOn` one split and
`testedOn` another.

*Dataset lineage*

- descendantOf: Describes the relationship from a derived dataset to its source
  datasets.
- ancestorOf: Describes the same lineage from a source dataset to its derived
  datasets.
- hasVariant: Describes the relationship from a dataset to an alternative form
  of it, such as another file format or a compressed copy.
- copiedTo: Describes the relationship from a dataset to a copy of it, such as
  a mirror.

For example, a corpus made by filtering and combining two web crawls is
`descendantOf` both crawls. A translated benchmark is `descendantOf` the
original benchmark.

*Preparation provenance*

A data preparation run, such as cleaning, labeling, or anonymization, can be
described by a Build element from the Build profile. The Build `hasInput` the
raw dataset, `hasOutput` the prepared dataset, `usesTool` the processing tool,
and is `invokedBy` the responsible Agent.

`descendantOf` states where a dataset came from; the Build states how, when,
and by whom it was prepared. Both may be used together.

*Use by AI models and agents*

These types go from a model or an agent to a dataset:

- trainedOn, pretrainedOn, and finetunedOn: Describe data that a model learned
  from.
- validatedOn, testedOn, and evaluatedOn: Describe data that a model was
  checked against.
- usesTool: Describes data that an AIAgent looks up as it runs, such as a
  knowledge base.

See the [AI profile](../AI/AI.md) for more on these types.

*Synthetic data*

- generates: Describes the relationship from a model or other generator to the
  dataset it generated.

For example, a language model `generates` a set of question-answer pairs. If
the pairs were based on real records, the synthetic dataset is also
`descendantOf` the dataset of those records, so that privacy and license
reviews can reach the source.

*Compliance and risk*

- hasDeclaredLicense and hasConcludedLicense: Describe the relationships from
  a dataset to its licenses.
- conformsTo: Describes the relationship from a dataset to a Specification,
  including a Regulation, that it conforms to.
- hasEvidence: Describes the relationship from a dataset to supporting
  evidence, such as a consent record or a bias audit report.
- hasAssociatedVulnerability: Describes the relationship from a dataset to a
  known Vulnerability, such as one caused by poisoned samples.

*Data removal and impact tracing*

- hasDeletedFile: Describes the relationship from a dataset to a file that was
  deleted from it, such as after an opt-out or takedown request.

To find what a removed file or a poisoned sample may have reached, follow
`ancestorOf`, or `descendantOf` in reverse, to the derived datasets. Then find
the models that are `trainedOn`, `pretrainedOn`, or `finetunedOn` any of them.
Those models may need review or retraining.

*Lifecycle scope*

The `usesTool` and `invokedBy` types shall be used with a
LifecycleScopedRelationship. Its `scope` property is "build" for a data
preparation run and "runtime" for an agent that looks up data as it runs.

The Build profile also requires the `hasInput` and `hasOutput` relationships
of a Build to be LifecycleScopedRelationships with the "build" scope.

*SBOM types in the data lifecycle*

The `sbomType` property of an Sbom indicates when and how the SBOM was made.
For a dataset, the types can be read as follows:

- design: Made while the dataset is planned. Lists the intended sources, some
  of which may not exist yet.
- source: Made from the raw data as collected and the preparation scripts.
- build: Made as part of preparation, such as cleaning, labeling,
  anonymization, or splitting.
- analyzed: Made from the finished dataset, such as by profiling it or by
  scanning it for licenses or personal information.
- deployed: Lists the dataset as installed on a system, such as a knowledge
  base loaded for an AI agent.
- runtime: Made by observing the running system. Lists the datasets actually
  accessed.

The lifecycles of data and models are linked: a dataset that is the output of
data preparation can be an input in the "source" SBOM of a model.

## Metadata

- id: https://spdx.org/rdf/3/terms/Dataset
- name: Dataset
