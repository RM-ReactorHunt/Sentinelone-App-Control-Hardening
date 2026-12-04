# Deploy Application Control in a pilot

## 1. Prepare the destination

- Confirm tenant entitlement, administrator permissions, supported agents, and online pilot endpoints. The console capture identifies Windows and macOS agent versions 26.2+.
- Choose an isolated test scope with dedicated, representative devices. Review scope inheritance and the effective policies already reaching each pilot endpoint. Verify scope membership and confirm that production endpoints are outside the pilot's reach.
- Record the current Application Control state, default action, inherited and local rules, and propagation settings. Export existing rules when the console offers an export and keep the export in the change record.
- Pick a pilot owner and a rollback owner. Verify an independent administrative access path, especially if the rules affect remote support, VPN, or management tooling.

## 2. Review the catalog before changing settings

- Review the CSV by operating system, action, category, and condition. Begin with a small set of named candidates with a documented business decision for each.
- Compare conditions with existing and inherited rules. Verify any overlap and precedence on a test endpoint. Common process names, launchers, helpers, and updaters deserve special review.
- Treat all 90 ALLOW entries as authorization candidates. Check the software owner, business need, approved distribution, signer, and path. Where the console supports it, narrow each authorization to the necessary identity and scope. Confirm how compound conditions behave on the endpoint.
- Prioritize workflow review for VPN and remote access, IT security tooling, file transfer, virtual machines and containers, browsers, PDF tools, and business collaboration software. Some of these applications may be essential to the organization.

## 3. Configure Application Control settings

Open **Policies and settings** → **Endpoint Security and Cloud Workload Security** → **Application Control** → **Application control settings**. Recheck the scope selector and confirm the effective policy before changing the module state.

Review existing explicit BLOCK rules at the pilot scope and its parents before enabling the module. Enable **Application Control** for the isolated pilot and select **Allow applications to run** for unmatched applications. Confirm the resulting status **Enabled (Unmatched apps are allowed)**. Import or create explicit **Monitor** rules for the chosen candidates and keep that action while gathering evidence.

![Application Control settings showing Allow applications to run selected](allow-unmatched-applications.png)

| Default action shown in the console | Effect for unmatched applications |
| --- | --- |
| Allow applications to run | Allows the application to run. Explicit matching rules still apply. |
| Monitor applications and record what would be blocked | Records the impact of default-deny for unmatched applications. Explicit matching rules still apply. |
| Block applications from running | Blocks unmatched applications. Evaluate default-deny separately after the approved inventory and recovery path have been tested. |

## 4. Create rules from CSV

1. Keep the repository CSV intact as the review baseline. Create a working copy with a small set of approved pilot candidates. Use a CSV-aware editor so descriptions with commas remain in a single field.
2. Compare the working copy to the destination console's import template or to a fresh export of a representative rule from that tenant. The public CSV retains the 24 source columns and uses UTF-8. Its `Scope Id`, `Scope Name`, and `Scope Path` fields are blank. It retains `SITE` and `false` as the source values for scope type and propagation. Use destination scope values only as required by the destination template. Never copy a scope ID across tenants.
3. For observation, verify whether the console's CSV format accepts the Monitor action. If it does, use the exact token accepted by the destination. Otherwise create the small set of Monitor rules through **Create a single rule**. Inspect the effective action on the test endpoint before launching any workflow.
4. In **Application control rules**, select **Create rule** → **Create rules from CSV**. Verify the selected scope and that every row in the pilot batch has the intended Monitor action. Submit the pilot batch and capture the import outcome and any row errors.
5. Reconcile the expected names, rule counts, actions, OS, conditions, and scope against the created rules. If an import succeeds in part, identify the rows already created before preparing any retry.
6. Use **Search related events** and confirm enforcement or monitoring with the [pilot acceptance checklist](PILOT-AND-ROLLBACK.md). Move a candidate from Monitor to Block only after approval and observe the effect before expanding scope.

![Application Control rules menu showing Create rules from CSV](create-rules-from-csv.png)

## 5. Expand by ring

Start with dedicated test endpoints. Add a representative business pilot, then expand one deployment ring at a time. Use the same reconciliation checks for each ring and keep a record of which rule batch reached each scope. Pause expansion if any required workflow breaks or the effective policy differs from the intended policy. Use the [rollback runbook](PILOT-AND-ROLLBACK.md) for recovery.
