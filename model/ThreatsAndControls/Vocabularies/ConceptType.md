SPDX-License-Identifier: Community-Spec-1.0

# ConceptType

## Summary

The ConceptType expresses the type of an existing concept.

## Description

An object in Threats & Controls may be associated to one or more ConceptReferences. The ConceptType defines the
currently supported types.

## Metadata

- name: ConceptType

## Entries

- securityRequirement: An externally defined security requirement. Using this reference type a Threat may be linked to a security requirement defined in a standard or norm.
- attackPattern: Represents an attack pattern (such as CAPEC); see <https://capec.mitre.org/data/index.html>
- attackTactic: Represents an attack tactic (compare MITRE ATT&CK); see <https://attack.mitre.org/>
- attackTechnique: Represents an attack technique (compare MITRE ATT&CK); see <https://attack.mitre.org/>
- attackProcedure: Represents an attack procedure
- weakness: Represents a weakness (such as CWEs) that may be exploited; see <https://cwe.mitre.org/data/index.html>
- securityControl: Represents a security control
- defenseTechnique: Represents a technique establishing a defense
- mitigation: An activity to reduce the potential impact
- counterMeasure: A derived measure to address a potential threat
