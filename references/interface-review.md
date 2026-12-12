# Review an interface around decisions

## Decision map

For each role, identify the question the screen should answer, decision it supports, action available to that role, data required, and failure consequences. Use actual business terms and validate labels with users.

For a CEO in an order-driven business, a possible hierarchy is:
1. Financial position: outstanding balances or other relevant measures, with clear time period and definition.
2. Opportunities and constraints: which stages or exceptions are associated with the balance, and what needs to happen next.
3. Operational details: orders, due dates, responsible teams, blockers and evidence.

This is not a universal layout. A safety-critical operation may need urgent hazards first; a factory worker may need the current job and safe next step rather than financial information. Avoid showing confidential information to roles that do not need it.

## Screen checks

- Can a representative user identify the main answer and next step without explanation?
- Are labels recognizable to the business? Are units, date ranges, status, sorting and filters clear?
- Is every prominent metric relevant to a decision? Are secondary details accessible without dominating the routine view?
- Can a user trace a summary to its source records and understand why a value appears?
- Are zero, unknown, stale, error, loading, and empty states different? Are warnings distinguishable without relying only on color?
- Are labels, contrast, text scaling, keyboard navigation and assistive technology appropriate for the target platform?
- Are actions authorized, reversible where possible, and protected against costly errors? Are critical controls visible at the moment they are needed?

## Financial integrity

Define amounts before designing charts. Outstanding balance is not cash received, profit, or guaranteed future cash. Specify currency, invoice/payment status, deductions, refunds, disputes, cancellations, and partial payments as applicable. Avoid double-counting across stages. Make dates and freshness clear. Do not treat a correlation between an order stage and an amount as proof that the stage is responsible for a delay. Provide drill-down, reconciliation, and source evidence where needed.

## Test with people

Give representative users a task, not navigation instructions. Example: identify which ready deliveries are associated with outstanding customer balances, then locate the relevant orders. Observe their route, misunderstandings, and requests for help. Record first-attempt success, time, error rate, ability to explain the number, and correct next action. Compare against the old experience where possible. Monitor repeat use and fewer unnecessary report requests after release, while checking that required reporting and oversight remain intact.

A quick five-second first-impression check can reveal unclear hierarchy; it is not a substitute for testing complete workflows. Use observed results, not a designer's impression, to claim success.
