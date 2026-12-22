SPDX-License-Identifier: Community-Spec-1.0

# NoneElement

## Summary

An Individual Value for Element representing a set of Elements with
cardinality (number/count) of zero.

## Description

NoneElement shall be used if the SPDX creator desires to assert that
there are NO elements for the given context of use.

For example, a Relationship with
`relationshipType`="ancestorOf",
`from`=Element1,
and `to`=NoneElement
is explicitly expressing an assertion that
Element1 has no descendants.

## Metadata

- name: NoneElement
- type: IndividualElement
- IRI: https://spdx.org/rdf/3.0.1/terms/Core/NoneElement

## Property Values

- name: "NONE"
