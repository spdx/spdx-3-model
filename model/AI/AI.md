SPDX-License-Identifier: Community-Spec-1.0

# AI

## Summary

The AI profile is designed to provide a standardized way of documenting and
sharing information about AI software packages (i.e. systems).

## Description

The AI namespace defines a set of concepts and data elements related to AI
system and model artifacts. These artifacts are the tangible outputs of the AI
development process, such as software packages, models, and datasets.

The AI profile uses Relationship Types from the Core profile to connect models
and agents to their data, origins, and evidence. In the lists below, the
relationship goes from the first Element named to the second.

*Data used by a model*

These types go from an AIPackage to a DatasetPackage:

- trainedOn: Describes the training data in general. Use it when the training
  phase is not known.
- pretrainedOn: Describes the data used in pre-training.
- finetunedOn: Describes the data used in fine-tuning.
- validatedOn: Describes the data used in validation, such as for tuning
  hyperparameters.
- testedOn: Describes the data used in testing, such as a held-out test set.
- evaluatedOn: Describes the data used in evaluation, such as a public
  benchmark.

For example, a chat model is `pretrainedOn` a web corpus, `finetunedOn` an
instruction dataset, and `evaluatedOn` a safety benchmark. If a model is both
`trainedOn` and `evaluatedOn` the same dataset, its scores may be unreliable.

*Model lineage*

- descendantOf: Describes the relationship from a derived model to its base
  model.
- ancestorOf: Describes the same lineage from a base model to its derived
  models.
- hasVariant: Describes the relationship from a model to an alternative form of
  it, such as a quantized or format-converted copy.
- dependsOn: Describes the relationship from an Element to a model it needs,
  such as from an application to its model.

For example, a fine-tuned model is `descendantOf` its base model. A merged
model is `descendantOf` each model that was merged. An adapter, such as a LoRA,
is `descendantOf` its base model and also `dependsOn` it, with the "runtime"
scope, because it cannot run alone.

These types do not say how a model was derived. The method, such as
"quantized" or "distilled", may be given in the `comment` property of the
relationship.

*Training provenance*

Training can be described as a build: it takes data, code, configuration, and
sometimes a base model as inputs, and produces a model as output.

A training or fine-tuning run can therefore be described by a Build element
from the Build profile. The Build `hasInput` the base model and the datasets,
`hasOutput` the resulting model, `usesTool` the training framework, and is
`invokedBy` the responsible Agent.

`finetunedOn` states which data shaped the model; the Build states how, when,
and by whom it was done. Both may be used together.

*AI agents*

- usesModel: Describes the relationship from an AIAgent to a model it uses.
- toolsAvailable: Describes the relationship from an AIAgent to a tool it may
  use.
- usesTool: Describes the relationship from an AIAgent to a tool it uses.
- invokedBy: Describes the relationship from an AIAgent to the Agent that
  invoked it, which may be another AIAgent.
- delegatedTo: Describes the relationship from an Agent to the `invokedBy`
  relationship that is carried out on its behalf.

For example, a retrieval-augmented generation (RAG) agent `usesModel` a
language model and `usesTool` a DatasetPackage that is its knowledge base. The
knowledge base is not training data, so `trainedOn` does not apply.

*Compliance and risk*

- conformsTo: Describes the relationship from a model to a Specification,
  including a Regulation, that it conforms to.
- hasEvidence: Describes the relationship from an Element to supporting
  evidence, such as an evaluation report or an audit record.
- hasDocumentation: Describes the relationship from a model to its
  documentation, such as a model card.
- hasDeclaredLicense and hasConcludedLicense: Describe the relationships from
  a model to its licenses.
- hasAssociatedVulnerability: Describes the relationship from a model to a
  known Vulnerability, such as a backdoor in its weights.

Relationships can be followed to find inherited obligations and risks. For
example, following `descendantOf` finds the licenses of the base models, and
following `ancestorOf` finds the models that a vulnerability in a base model
may also affect.

*Synthetic data and distillation*

A teacher model `generates` a synthetic dataset, and a student model is
`trainedOn` that dataset. Following these two relationships shows that the
student was influenced by the teacher, even if no weights were shared.

*Lifecycle scope*

The `dependsOn`, `usesTool`, `invokedBy`, and `delegatedTo` types shall be used
with a LifecycleScopedRelationship. Its `scope` property tells, for example, a
tool used in training ("build") from a tool used by a deployed agent
("runtime").

## Metadata

- id: https://spdx.org/rdf/3/terms/AI
- name: AI
