# Attack angles

Work through each angle against the whole plan. Skip those that don't apply. The questions are starting points, not a checklist to tick.

## Contradictions and unclear wording
- Do two places give different numbers, names, statuses, roles or limits for one thing?
- Would two builders read a sentence and build two different things?

## Failure cases
- Bad, empty, huge or repeated input. A double-clicked button or a retried request.
- Two people acting on the same thing at once.
- An outside service that is slow, down, or sends the same message twice.
- Cancel, refund, edit or delete after a later step has already used the record.
- A status with no way out, or a transition nobody defined.
- Time zones, midnight, week and month boundaries.

## Security, privacy and permissions
- For each endpoint and page: what stops one user reading or changing another's data by altering an ID?
- Who can create accounts, change roles or reset passwords, and can it be abused?
- Are incoming webhooks and uploads checked? Is anything limited by rate?
- What personal data is kept, who sees it, does it end up in logs, can it be deleted?

## Setup mistakes
- Is every key and secret the features need listed, and kept out of the client?
- Is there a way to deploy, migrate, back up and roll back?
- Do development, test and production share anything they shouldn't?
- Do the chosen plans and free tiers allow the expected load, storage, emails and jobs?

## Running it in production
- When something breaks, how does anyone find out? Is there error tracking, useful logs, an alert, and someone named to receive it?
- Could a failure go unnoticed for days (a job that stops running, emails that stop sending)?
- What does it cost each month at the expected load, and what happens to the bill if usage grows tenfold?

## Accessibility
- Can every flow be completed with a keyboard alone and with a screen reader?
- Does any meaning rely on colour only, such as a status shown only as a red or green dot?
- Do forms, errors and dialogs say what they are, not just how they look?

## Plan against existing code
Only when the project already has code.
- Does the plan contradict what the code already does: a different stack, schema, route names or statuses?
- Does it assume something exists that doesn't, or plan to rebuild something that already works?
- Is there a migration path for existing data and users, or does the plan quietly assume a fresh start?

## Scope, deadline and team
- Can the must-haves be built by this team in this time? Show the arithmetic: rough hours per feature against hours available, stating any hours-per-week you assumed. Present it as an estimate.
- What could move to a later version without breaking the main purpose?
- Does one person or task block everyone else?
- Is there a part built for scale the plan doesn't expect?

## Cannot be checked
- Is a feature or requirement so loose that no test could say whether it works?

## Missing human steps
- Accounts, keys, approvals, domain, app store or payment provider checks that only a person can do, some taking days.
- Paid services without a spending limit.
- Content, data or legal text someone has to supply.

## Outdated or wrong technology claims
- Services, free tiers, versions or APIs that have changed or been retired. Check them; don't trust memory.
- A library or service asked to do something it can't.

## Extra checks for spec-planner files
- Every Must feature has a route, page or command, and a task.
- Every business rule says where it is enforced, and a UI-only rule is a finding.
- Every API call a page makes exists, and every field it needs is in the schema.
- Every page has copy, including empty, loading and error states.
- Status names match across the domain, schema and copy files.
- No file marked Approved still has open questions.
- Task order respects dependencies and shared-file ownership.
