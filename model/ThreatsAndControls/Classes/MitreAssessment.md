SPDX-License-Identifier: Community-Spec-1.0

# MitreAssessment

## Summary

Assessment based on the MITRE Scope vocabulary.

## Description

Assessment based on the MITRE Scope vocabulary.
See <https://cwe.mitre.org/data/xsd/cwe_schema_v7.2.xsd> or <https://capec.mitre.org/data/xsd/ap_schema_v3.5.xsd>.

## Metadata

- name: MitreAssessment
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
- accessControl
  - type: Level
  - minCount: 0
  - maxCount: 1
- accountability
  - type: Level
  - minCount: 0
  - maxCount: 1
- authentication
  - type: Level
  - minCount: 0
  - maxCount: 1
- authorization
  - type: Level
  - minCount: 0
  - maxCount: 1
- nonRepudiation
  - type: Level
  - minCount: 0
  - maxCount: 1
- other
  - type: Level
  - minCount: 0
  - maxCount: 1
