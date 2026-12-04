# SentinelOne Application Control Hardening

![SentinelOne App Control Hardening cover artwork](sentinelone-app-control-hardening.png)

A community-maintained execution-control baseline for **SentinelOne Singularity Application Control** on Windows and macOS. V2.1 includes 1,038 candidate rules across 35 categories, a review workbook, and a monitor-first deployment guide. It covers unauthorized software, shadow AI desktop applications, remote access utilities, and tools with legitimate administrative or security uses.

> [!IMPORTANT]
> Start in an isolated pilot scope with explicit **Monitor** rules. The **Allow applications to run** default applies only to unmatched applications. A matching explicit **BLOCK** rule can still prevent execution. Selecting **Monitor** as the default also leaves matching explicit rules in effect.

## Start Here

1. Review the [rule catalog](CATALOG.md) and [V2.1 knowledge base](NeverOff_Application_Control_Hardening_V2.1_Knowledge_Base.xlsx).
2. Use the [illustrated deployment guide](DEPLOYMENT.md) to prepare a pilot and compare the public [CSV](sentinelone-app-control-v2.1.csv) with your tenant's import template.
3. Use the [pilot validation and rollback runbook](PILOT-AND-ROLLBACK.md) before changing any pilot candidate to Block or widening scope.

| V2.1 catalog | Windows | macOS | Total |
| --- | ---: | ---: | ---: |
| BLOCK candidates | 935 | 13 | 948 |
| ALLOW candidates | 90 | 0 | 90 |
| Total | 1,025 | 13 | 1,038 |

## Compatibility and Validation

The supplied console shows Application Control support for **Windows and macOS agents 26.2+**. Check entitlement, scope permissions, and the agent and OS matrix for your tenant. SentinelOne's product page documents CSV import and monitoring capabilities. [SentinelOne Singularity Application Control](https://www.sentinelone.com/platform/singularity-application-control/)

The CSV and workbook inventory reconcile across all 1,038 rules. Verify the published downloads against [SHA-256 checksums](SHA256SUMS.txt). Console import, condition matching, inheritance, and endpoint enforcement require validation in your tenant. See the [changelog](CHANGELOG.md) for publication changes.

## Console Walkthrough

| Step | Console reference |
| --- | --- |
| Enable Application Control in the pilot and confirm the default for unmatched apps | [Allow applications to run](allow-unmatched-applications.png) |
| Open the import menu after preparing a monitor-only pilot batch | [Create rules from CSV](create-rules-from-csv.png) |
| Understand the impact of emergency disablement before the change window | [Disable application control warning](disable-application-control.png) |

## Project and Support

Maintained by Rainieri Marmolejos Cabrera under [RM-ReactorHunt](https://github.com/RM-ReactorHunt). The V2.1 knowledge base is credited to Never Off Technology. The cover is illustrative and its dashboard figures are mock data. SentinelOne product names, marks, and console UI identify the product. This independent community project has no SentinelOne endorsement.

See [contributing](CONTRIBUTING.md) for rule changes and [security reporting](SECURITY.md) for sensitive findings.
