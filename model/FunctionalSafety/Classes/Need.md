SPDX-License-Identifier: Community-Spec-1.0

# Need

## Summary

A Need is condition, objective or capability desired by a Role.

## Description

A Need represents the high-level intent expressed by `Role`. It defines the problem space or desired capability before it is translated into verifiable system requirements.

This entity captures the natural language expression of the Need via the need property, ensuring the originating `Role` voice is preserved in the model.  Needs are distinct from System Requirements; needs express the underlying value, constraint or necessity that justifies the system's existence or behavior. Traceability from derived `Requirements` back to `Need` using the RelationshipType 'associatedWith' ensures alignment with originating expectations across business, mission, operational, and stakeholder contexts.

## Metadata

- name: Need
- SubclassOf: /Core/Element
- Instantiability: Concrete

## Properties

- need
  - type: xsd:string
  - minCount: 1
- /Core/rationale
  - type: xsd:string
  - minCount: 0
  - maxCount: *
- needStatus
  - type: NeedStatusType
  - minCount: 0
  - maxCount: 1
- needPriority
  - type: /Core/DefinedType
  - minCount: 0
  - maxCount: 1

## External properties restrictions

- /Core/Element/name
  - minCount: 1
