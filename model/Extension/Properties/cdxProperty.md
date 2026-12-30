SPDX-License-Identifier: Community-Spec-1.0

# cdxProperty

## Summary

Provides a CycloneDX-compatible property entry.

## Description

The `cdxProperty` property lets a `CdxPropertiesExtension` carry metadata in
the format used by CycloneDX `properties`. Each `CdxPropertyEntry` has a name
and an optional value.

Unlike key-value stores, properties in CdxPropertiesExtension support duplicate
names, each potentially having different values.

## Metadata

- name: cdxProperty
- Nature: ObjectProperty
- Range: CdxPropertyEntry
