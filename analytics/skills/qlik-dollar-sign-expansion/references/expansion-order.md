# Expansion order

`$(=expr)` evaluates a Qlik expression and substitutes its scalar result before
the containing chart expression is evaluated. `$(vVar)` substitutes the text
of a Qlik variable. Neither notation instructs the agent to execute shell code.

For example, with a supplied maximum year of 2025:

```text
Before: Sum({<Year={$(=Max(Year))}>} Sales)
After:  Sum({<Year={2025}>} Sales)
```

Expansion is not a per-record loop. For actual application results, verify the
active selections, alternate state, and variable definition in the consuming
Qlik environment. This skill does not connect to that environment.
