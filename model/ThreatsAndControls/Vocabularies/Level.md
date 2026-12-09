SPDX-License-Identifier: Community-Spec-1.0

# Level

## Summary

Levels are metric values.

## Description

Metrics using Level as value type allow the evaluation according to predefined values. See Entries section for details.
The exact semantics of the levels low, medium, and high is dependent on the property measured.

## Metadata

- name: Level

## Entries

- undefined: The value is not known or not yet determined
- ignore: The metric is not evaluated; it does not apply or does not make sense in a given context
- none: The metric was evaluated to be not relevant
- low: The metric was evaluated to low
- medium: The metric was evaluated to medium
- high: The metric was evaluated to high
