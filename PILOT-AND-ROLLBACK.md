# Pilot acceptance and rollback

## What to verify

Record each result with the pilot endpoint, agent version, scope, application, rule name, expected verdict, actual verdict, and event timestamp. Confirm that events correspond to the current policy revision after it reaches the endpoint.

| Test | Evidence to capture |
| --- | --- |
| Approved apps and dependencies | Critical applications, child processes, helpers, installers, and updates complete normally. |
| Candidate rule in Monitor | A matching launch produces the intended monitoring evidence and the application can still run under the effective pilot policy. |
| Candidate rule in Block | A matching launch is denied on the pilot endpoint and the expected decision is visible in related events. |
| Unmatched app | A known-good unmatched app behaves according to the selected default action. |
| Existing and inherited rules | Effective scope, relevant overlaps, and actual outcomes match the change record. |
| Operational recovery | Administrative access, remote support, VPN, endpoint management, backups, and recovery tools work after policy refresh and reboot. |

Cover the scheduled work that a pilot might otherwise miss, including patching, backup jobs, and periodic business processes. Advance only when required workflows pass, all unexpected denies are resolved, the imported batch reconciles with the expected rules, and the rollback owner has verified recovery access.

## Decision record

Record the scope, endpoints, application owner, matched identity, reason for the policy decision, approver, effective rule action, and reassessment date for every exception. Recheck exceptions when the application or its publisher changes.

## Rollback order

1. Pause further imports and ring expansion. Identify the affected endpoints, the effective rule, its source scope, and the change introduced in this rollout.
2. Restore the smallest affected change. Remove a newly introduced rule, change it back to Monitor where supported, or restore the prior settings at the source scope using the verified pre-change configuration. If the issue is default-deny for an unmatched app, restore the previous default action. An unmatched default change does not lift an explicit match.
3. Confirm that updated policy reached the affected endpoints. Repeat the failed workflow and verify recovery with the application owner.
4. If the failing rule cannot be isolated and critical operations remain affected, follow the approved emergency process for the affected scope. The **Disable application control** dialog states that Application Control rules stop being enforced and applications run without Application Control monitoring. Record the owner and time of disablement, then restore the approved configuration once the issue is isolated.

![Emergency confirmation dialog for Disable application control](disable-application-control.png)

After recovery, document the failure mode, scope affected, rollback time, and evidence required before retrying.
