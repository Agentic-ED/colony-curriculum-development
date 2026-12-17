Made-up sample material for the test prompts. Northwind Billing is not a real company.

JOB DESCRIPTION: Tier 2 Support Agent, Northwind Billing
- Takes tickets that Tier 1 could not close within 30 minutes.
- Reproduces the customer's problem in the sandbox account before proposing a fix.
- Reads application logs in the Log Viewer to find the failing step.
- Fixes failed invoice runs, payment gateway sync errors and tax setup mistakes.
- Writes the fix into the ticket so the customer and Tier 1 can follow it.
- Escalates to Engineering only with a completed escalation form.
- Writes or updates a knowledge base article when the same problem comes in three times.

TROUBLESHOOTING SOP (v3)
1. Confirm scope: which account, which invoice run, since when.
2. Reproduce in the sandbox. If you cannot reproduce in 20 minutes, ask the customer for a screen recording.
3. Open the Log Viewer and filter by account ID and the last 24 hours. Find the first ERROR line.
4. Match the error code to the Known Errors table. Apply the listed fix if there is one.
5. If there is no match, check the gateway status page, then the tax table version.
6. Escalate to Engineering only if steps 1 to 5 fail. The form needs: account ID, steps to reproduce, the first ERROR line and what you tried.
7. Close the ticket with a plain-language summary. Tag it with the error code.
