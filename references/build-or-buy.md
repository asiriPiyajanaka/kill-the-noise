# Build or buy

Start with the job, not a vendor's feature list. Establish normal and exceptional workflows, volume, users, existing source of truth, data sensitivity, integrations, and non-negotiable constraints. Ask which parts of a requested product would actually be used and why.

Compare feasible options:

| Option | When it may fit | What to check |
|---|---|---|
| No software change | A label, training gap, or process change solves the problem | Adoption, ownership, unintended work |
| Configure existing tools | Required behavior already exists | Fit, permissions, limitations |
| Extend existing software | Small domain-specific workflow fits the current architecture | Data ownership, tests, maintenance, authorization |
| Integrate | External capability is useful or difficult to reproduce | Sync, failures, duplicate records, cost, vendor dependency |
| Buy | Mature specialized capability or substantial operational burden | Actual feature use, total cost, compliance fit, exit path |
| Build | Distinct workflow, strong ownership, or better fit justifies lifecycle cost | Delivery, security, support, backups, upgrades, staffing, migration |

Compare over an explicit time horizon. Separate one-time cost, recurring subscriptions, maintenance, infrastructure, support, training, migration, downtime, and exit cost. Use real numbers when supplied; label estimates and unknowns. Do not assume generated code is free to operate or that SaaS is always wasteful.

For inventory, examine item types, receiving, usage, adjustments, returns, units, warehouses, transfers, lot/serial tracking, reconciliation, and exception handling. Only introduce controls that are justified, but do not omit controls that the business or applicable rules require. When a workflow is poorly understood, prototype or observe before committing to a replacement. Keep a rollback and migration plan for consequential changes.

Deliver a recommendation, why simpler options do or do not fit, minimum scope, assumptions, risks, and what evidence would change the decision.
