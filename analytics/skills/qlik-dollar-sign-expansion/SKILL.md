---
name: qlik-dollar-sign-expansion
description: >-
  Explain Qlik dollar-sign expansion in chart expressions and set analysis.
  Use when a user asks why a variable or calculated value expands differently
  from an expression evaluated per row. Requires only the expression and
  sanitized sample values supplied by the user; no tenant access is needed.
license: Apache-2.0
metadata:
  author: withdave
  version: 1.0.0
  provenance: community
  tags:
    - community-contributed
    - qlik
    - analytics
    - expressions
---

# Qlik Dollar-Sign Expansion

Explain expansion order using the user's expression without executing it or
modifying a Qlik app.

## Instructions

1. Ask for the expression, variable definition, and expected result if missing.
   Request sanitized values rather than credentials or production records.
2. Identify variable expansion and calculated expansion. Use the
   [expansion reference](references/expansion-order.md) for the distinction.
3. Show the expanded expression using the supplied example values. Label any
   assumed values explicitly.
4. Explain the difference between expansion and subsequent chart aggregation.
   Mention that selections and chart context can affect the calculated value.
5. Propose a corrected expression if necessary. Do not claim it was tested in
   the user's app.

## Worked example

Given `Sum({<Year={$(=Max(Year))}>} Sales)` and an explicitly supplied maximum
year of 2025, the expanded expression is `Sum({<Year={2025}>} Sales)`.
The expansion supplies the year before the aggregation evaluates the set.
This illustrates substitution only; it does not verify results in a live app.
