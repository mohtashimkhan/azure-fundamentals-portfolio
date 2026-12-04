# Project 1: Governed Environment on Azure

A small, zero-cost Azure governance lab built on an Azure for Students subscription. It shows how resource groups, tags, Azure Policy, RBAC and resource locks work together to keep an environment organised and protected.

**Skills shown:** resource organisation, tagging standards, policy enforcement (Deny), role-based access control and scope inheritance, resource locks.
**AZ-900 domain:** Management and governance.
**Cost:** no billable resources were deployed. Policy, tags, RBAC and locks are free.

## What I built

| Step | What I did | Evidence |
|---|---|---|
| 1. Resource groups and tags | Created `rg-govlab-dev` and `rg-govlab-prod`, each tagged `owner`, `environment` and `project` | `project-1-02-*` |
| 2. Azure Policy | Assigned the built-in policy "Require a tag and its value on resources" to `rg-govlab-dev` with the **Deny** effect (`environment=dev`) | `project-1-03-*`, `project-1-04-*` |
| 3. Access control (RBAC) | Reviewed role assignments and effective access at resource group scope | `project-1-05-*` |
| 4. Resource lock | Added a **Delete** lock to `rg-govlab-prod` and confirmed deletion is blocked | `project-1-06-*`, `project-1-07-*` |

## Conventions

- Resource groups: `rg-<project>-<environment>`
- Tags: `owner=mohtashim`, `environment=dev|prod`, `project=govlab`
- Policy assignment: `require-environment-tag-dev`
- Lock: `lock-prod-nodelete`

## Walkthrough

### 1. Resource groups and tags
Two resource groups separate dev from prod. Consistent tags make resources searchable and let cost be grouped by owner or environment later.

- `project-1-02-tags-dev-edit-redacted.png`: tag values on the dev group

  ![project-1-02-tags-dev-edit-redacted.png](screenshots/project-1-02-tags-dev-edit-redacted.png)

- `project-1-02-tags-prod-review-redacted.png`: tag values on the prod group

  ![project-1-02-tags-prod-review-redacted.png](screenshots/project-1-02-tags-prod-review-redacted.png)


### 2. Azure Policy
The policy denies any resource created in `rg-govlab-dev` unless it carries the tag `environment=dev`.

- `project-1-03-policy-assignment-review-redacted.png`: assignment review before saving

  ![project-1-03-policy-assignment-review-redacted.png](screenshots/project-1-03-policy-assignment-review-redacted.png)

- `project-1-03-policy-assignment-redacted.png`: assignment overview showing scope, definition and **Deny** effect. The "100% compliant" figure only means 0 resources have been evaluated yet.

  ![project-1-03-policy-assignment-redacted.png](screenshots/project-1-03-policy-assignment-redacted.png)


**Test.** I started creating a storage account in `rg-govlab-dev` without the tag. Validation failed with the message *"Resources in rg-govlab-dev must be tagged environment=dev."*

- `project-1-04-policy-denied-redacted.png`: the denial

  ![project-1-04-policy-denied-redacted.png](screenshots/project-1-04-policy-denied-redacted.png)

- `project-1-04a-tag-added.png`: adding `environment=dev`

  ![project-1-04a-tag-added.png](screenshots/project-1-04a-tag-added.png)

- `project-1-04b-validation-passed.png`: the same wizard now passes validation

  ![project-1-04b-validation-passed.png](screenshots/project-1-04b-validation-passed.png)


I stopped before clicking Create, so no storage account was deployed. The two attempts used slightly different storage settings; the tag was the variable that changed the outcome.

### 3. Access control (RBAC)
Role assignments at `rg-govlab-prod` show **Owner**, inherited from the subscription, with no deny assignments. This illustrates scope and inheritance: a role assigned at a higher scope flows down to the resource groups beneath it.

- `project-1-05-iam-check-access.png`

  ![project-1-05-iam-check-access.png](screenshots/project-1-05-iam-check-access.png)

- `project-1-05-iam-role-assignments-redacted.png`

  ![project-1-05-iam-role-assignments-redacted.png](screenshots/project-1-05-iam-role-assignments-redacted.png)


*Scope note: RBAC was reviewed at resource group scope. Testing with a second identity was out of scope in the student tenant.*

### 4. Resource lock
A **Delete** lock on `rg-govlab-prod` protects it from accidental removal. When I tried to delete the group, Azure refused: *"Resource group rg-govlab-prod has locks applied. Remove the locks before deleting."*

- `project-1-06-lock-created-redacted.png`

  ![project-1-06-lock-created-redacted.png](screenshots/project-1-06-lock-created-redacted.png)

- `project-1-07-lock-blocks-delete-redacted.png`

  ![project-1-07-lock-blocks-delete-redacted.png](screenshots/project-1-07-lock-blocks-delete-redacted.png)


## What I learned

- **Tags** are metadata for organisation and cost tracking; they do not enforce anything on their own.
- **Azure Policy** enforces rules at deployment time. The **Deny** effect blocks non-compliant resources before they exist, whereas an audit effect only reports on them.
- **RBAC** assignments are scoped and inherited. Least privilege means granting the narrowest role at the narrowest scope that works.
- **Resource locks** protect against accidental deletion or change regardless of role, even for an Owner, and must be removed before the protected resource can be deleted.

## Cleanup

The lock was removed after testing. The empty resource groups and the policy assignment cost nothing and were kept so the demo can be re-run.

## Notes on screenshots

Screenshots are redacted to remove email addresses, tenant names and subscription IDs.
