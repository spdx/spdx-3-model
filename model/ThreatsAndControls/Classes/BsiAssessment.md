SPDX-License-Identifier: Community-Spec-1.0

# BsiAssessment

## Summary

Assessment using metrics as outlined in the BSI documentation. 

## Description

Assessment using metrics as outlined in the BSI documentation.
See <https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Grundschutz/International/Basic_Security.pdf?__blob=publicationFile&v=2>

## Metadata

- name: BsiAssessment
- SubclassOf: Assessment
- Instantiability: Concrete

## Properties

- confidentiality
  - type: Level
  - minCount: 0
  - maxCount: 1
- integrity
  - type: Level
  - minCount: 0
  - maxCount: 1
- availability
  - type: Level
  - minCount: 0
  - maxCount: 1
- authenticity
  - type: Level
  - minCount: 0
  - maxCount: 1
- bindingCharacter
  - type: Level
  - minCount: 0
  - maxCount: 1
- reliability
  - type: Level
  - minCount: 0
  - maxCount: 1
- nonRepudiation
  - type: Level
  - minCount: 0
  - maxCount: 1