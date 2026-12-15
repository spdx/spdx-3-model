SPDX-License-Identifier: Community-Spec-1.0

# Operations

## Summary

The Operations profile defines fields for describing the business context of the software that cannot (or not yet) be directly extracted from the source repository. Operations include technical operations and business operations.

## Description

The Operations profile provides a common basis for aligning tool and infrastructure interfaces during development. It is not primarily intended for data exchange between organizations in the software supply chain. The initial focus is business operations. Organizations are expected to keep most of this information internally. Some information, such as an Export Control Classification Number, may help an organization determine what to share later in the supply chain.

The information about an Element shall describe facts about the distribution and business context of the Element brought into the market, that could consist of several deliverables. The relation between Element and Deliverable targets can be one to many.

The information about deliverables shall provide more detailed information about the software item already in early phases of the product lifecycle, where the content may still be a planning or intended value that can be replaced and updated by real values in further phases (e.g. used programming language, used frameworks).

The Operations assessment descriptions are patterns for business relevant assessments like an ExportControl assessment to manage all necessary inputs for such an assessment from all over the SPDX model.

## Metadata

- id: https://spdx.org/rdf/3/terms/Operations
- name: Operations
