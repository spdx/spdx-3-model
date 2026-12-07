SPDX-License-Identifier: Community-Spec-1.0

# ScopeType

## Summary

The ScopeType enables to limit the scope of a ConceptRelationship.

## Description

A referenced concept may be a parent concept for various child concepts. This is in especially the case, when the
reference target is a taxonomy.

## Metadata

- name: ScopeType

## Entries

- node-only: Only the object shall be referenced; its children are not implied
- subtree: The object and its subtree are implied
- descendants-only: The object itself is not implied; yet all children are implied
