# V2.1 Rule Catalog

Use the [public CSV](sentinelone-app-control-v2.1.csv) to prepare tenant-specific pilot batches. Use the [knowledge base](NeverOff_Application_Control_Hardening_V2.1_Knowledge_Base.xlsx) to review coverage, provenance, and candidate dispositions. The CSV contains 948 BLOCK and 90 ALLOW rules. All 90 ALLOW candidates are Windows rules.

| Workbook tab | Contents |
| --- | --- |
| **Coverage** | Counts for all 35 categories, broken down by action and operating system |
| **Inventory** | All 1,038 rules, including native rule name, operation, OS, match fields, and evidence where documented |
| **Allowlist** | 90 authorization candidates that need a business owner and identity review |
| **Shadow AI** | 57 desktop execution rules, including 55 BLOCK and 2 ALLOW |
| **AI Investigation** | 61 research entries with evidence and a suggested disposition. Check the inventory by rule name or indicator before treating any entry as policy. |

The catalog covers remote access and RMM, VPN and tunneling, file transfer, cloud sync, browsers, virtualization, desktop AI, and software with administrative or security uses. A BLOCK candidate reflects an execution policy decision and does not classify the software as malicious. Use separate controls for browser access to web-based services.

## Review Match Conditions

- 1,035 rules use a process name alone. Check for name collisions, launchers, updaters, and helper processes.
- Two macOS rules use application paths alone. One Windows rule includes a process name, path, and publisher. Confirm path behavior and how your tenant evaluates combined conditions.
- Review existing and inherited policy for overlaps. For each proposed ALLOW, verify the approved publisher, distribution, path, and business owner where available.
- Review research indicators against current vendor evidence and your own pilot telemetry. Treat worksheet evidence links as references and use approved sample-handling procedures.

## Verify Downloads

The public CSV clears three source tenant fields and uses CRLF line endings. The remaining field values and order match the original export. Use the public file as the review baseline and make edits in a separate working copy.

From the repository root, run the command for your platform and compare the output with [SHA256SUMS.txt](SHA256SUMS.txt).

```powershell
Get-FileHash -Algorithm SHA256 .\sentinelone-app-control-v2.1.csv
```

```sh
shasum -a 256 -c SHA256SUMS.txt
```

The checksums detect byte changes. A successful checksum comparison does not validate compatibility or enforcement. Follow the [deployment guide](DEPLOYMENT.md) to check both in your tenant.
