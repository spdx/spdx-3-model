SPDX-License-Identifier: Community-Spec-1.0

# priority

## Summary

The relative ranking or precedence assigned to a Need.

## Description

The priority property captures the consolidated ranking of a Need after evaluating independent decision factors—such as business value, importance, urgency, risk, cost, and technical feasibility during the Needs Analysis and Requirements Analysis phases.

By referencing a `/Core/DefinedType`, the property supports standardized classification schemes (e.g., MoSCoW: Must, Should, Could, Won't Have; ordinal levels: High, Medium, Low; or structured multi-variable schemes defined by a referenced Specification that encode independent axes such as importance and urgency) that can be consistently applied across a project. This enables structured trade-off analysis, automated validation, and traceability across the system life cycle, ensuring the highest-precedence Needs are addressed first when resources are constrained. Priority assignments may be updated over time as Needs evolve or project constraints shift.

## Metadata

- name: priority
- Nature: ObjectProperty
- Range: /Core/DefinedType
