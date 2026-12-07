SPDX-License-Identifier: Community-Spec-1.0.

# availability

## Summary

The property measures availability.

## Description

Depending on the context of the assessment the metric covers different aspects outlined as follows:

| **Impact**                                                           | **Protection**                                                               | **Demand**                                                                              |
|----------------------------------------------------------------------|------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------|
| Measures the impact of disrupts of access to information or systems. | Measures the protection ensuring information and systems are kept reachable. | Measures the level to which information or systems requires timely and reliable access. |

Reference metrics:

- [CVSS metrics of VI and SI](https://www.first.org/cvss/v4.0/specification-document#Confidentiality-Integrity-and-Availability-Requirements-CR-IR-AR) -
  Since availability refers to the accessibility of information resources, attacks that consume network bandwidth, 
  processor cycles, or disk space all impact the availability of a system.
- [BSI Basic Protection](https://www.bsi.bund.de/SharedDocs/Downloads/EN/BSI/Grundschutz/International/bsi_it_gs_comp_2022.pdf?__blob=publicationFile&v=2):
  Services, information, and the functions of IT systems, IT applications, and IT networks are
  considered available when users are able to access them as intended at all times
  
## Metadata

- name: availability
- Nature: ObjectProperty
- Range: Level

