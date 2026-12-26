SPDX-License-Identifier: Community-Spec-1.0

# cdxProperty

## Summary

Provides a CycloneDX-compatible property entry.

## Description

Each `CdxPropertyEntry` has a name and an optional value.

This is intended to be compatible with the CycloneDX property `properties`.

Unlike key-value stores, properties in CdxPropertiesExtension support duplicate
names, each potentially having different values.

## Metadata

- name: cdxProperty
- Nature: ObjectProperty
- Range: CdxPropertyEntry
