SPDX-License-Identifier: Community-Spec-1.0.

# integrity

## Summary

The property measures integrity.

## Description

Depending on the context of the assessment the metric covers different aspects outlined as follows:

| **Impact**                                                  | **Protection**                                                       | **Demand**                                                                     |
|-------------------------------------------------------------|----------------------------------------------------------------------|--------------------------------------------------------------------------------|
| Measures the impact of unauthorized changes to information. | Measures the protection against unauthorized changes of information. | Measures the level to which information is protected from unauthorized change. |

Reference metrics:

- [CVSS metrics of VI and SI](https://www.first.org/cvss/v4.0/specification-document#Confidentiality-Integrity-and-Availability-Requirements-CR-IR-AR): 
  Integrity refers to the trustworthiness and veracity of information. Integrity of a system 
  is impacted when an attacker causes unauthorized modification of system data.
- [BSI Basic Protection](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Grundschutz/International/bsi_it_gs_comp_2022.pdf?__blob=publicationFile&v=2):
  Integrity refers to ensuring the correctness (intactness) of data and the correct functioning of
  systems. When the term "integrity" is used in connection with the term “data”, it means that
  the data in question is complete and unchanged. In information technology terms, however,
  integrity is typically used more broadly to describe “information”. The term “information” is
  used for data that, depending on the context, can be associated with certain attributes, such as
  the author or the time and date of creation. Loss of the integrity of information can therefore
  mean that it was changed without authorisation, the information regarding the author was
  tampered with, or that the date of creation was manipulated.
  
## Metadata

- name: integrity
- Nature: ObjectProperty
- Range: Level
