# Methodology

Solstice synthetic datasets are built to simulate operating environments, not
just individual records.

## Public Principles

1. **Relational first**

   Tables should join cleanly through stable synthetic IDs. A useful agent task
   should require evidence across systems.

2. **Causal plausibility**

   Incidents should create follow-up tasks. Support load should affect account
   health. Deployments should connect to pull requests and services.

3. **Privacy-safe by construction**

   Public packs omit real people, real customers, real logs, secret material,
   private notes, and production system identifiers.

4. **Dashboard-ready**

   Public samples include metric definitions, dashboard suggestions, schemas,
   and validation output where practical.

5. **Agent-ready**

   Datasets should support tasks like retrieval, summarization, prioritization,
   workflow recommendation, and audit-friendly explanation.

## Release Levels

| Level | Description |
| --- | --- |
| Card only | Public description, schema sketch, intended use, limits |
| Tiny sample | Small static sample for inspection |
| Public pack | Releasable data package with docs and validation |
| Commercial pack | Larger private package or custom buyer-specific output |

## Validation Checks

Public packs should include some combination of:

- stable primary keys
- foreign-key consistency
- row counts by table
- synthetic data statement
- license
- schema documentation
- audit or validation report
- example agent tasks
