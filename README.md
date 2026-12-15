# Microsoft Sentinel Detection Engineering Lab

## Project Overview

This project explores detection engineering using Microsoft Sentinel, Kusto Query Language (KQL), Windows Security Event Logs, and the MITRE ATT&CK framework.

Four custom scheduled analytics rules were developed to identify potentially suspicious authentication, privilege-management, and process-execution activity within a Windows SOC lab.

The project focuses on creating detection logic, investigating security events, tuning rules to reduce false positives, and documenting SOC analyst workflows.

## Lab Environment

- **SIEM:** Microsoft Sentinel
- **Cloud platform:** Microsoft Azure
- **Endpoint:** Windows virtual machine (`soc-lab-vm`)
- **Log collection:** Azure Monitor Agent and Data Collection Rules
- **Log source:** Windows Security Events
- **Query language:** Kusto Query Language (KQL)

## Detection Rules

| Detection | Windows Event ID | MITRE ATT&CK |
|---|---|---|
| Brute-force login attempts | 4625 | T1110.001 — Password Guessing |
| Local administrator-group modification | 4732 | T1098.007 — Additional Local or Domain Groups |
| Encoded PowerShell execution | 4688 | T1059.001 — PowerShell |
| Suspicious Office child process | 4688 | T1204.002 — Malicious File |

The KQL queries are available in the `rules/` directory.

## Detection Engineering Approach

1. Investigated Windows event signatures associated with four security techniques.
2. Configured Windows Security Event collection in Microsoft Sentinel.
3. Developed and enabled four scheduled analytics rules using KQL.
4. Generated controlled authentication, administrator-group and PowerShell activity in the lab.
5. Examined resulting event data and verified Sentinel incident generation for the tested scenarios.
6. Refined KQL filtering, alert thresholds and investigation fields.
7. Mapped the detections to MITRE ATT&CK and documented potential false positives.

## False-Positive Considerations

- **Brute force:** Mistyped passwords and outdated stored credentials can cause repeated authentication failures.
- **Administrator-group changes:** Authorized IT provisioning may create legitimate alerts.
- **Encoded PowerShell:** Approved automation may use encoded commands.
- **Office child processes:** Legitimate Office integrations or automation may launch command interpreters.

Detection results should be investigated in context before classifying activity as malicious.

## Evidence

Screenshots of Windows Security events, Sentinel query results, analytics-rule configurations and confirmed incidents are organised in the `screenshots/` directory.

## Skills Demonstrated

- SIEM configuration and log analysis
- KQL detection engineering
- Windows Event ID investigation
- Microsoft Sentinel analytics rules
- Security alert and incident investigation
- MITRE ATT&CK mapping
- Detection tuning and false-positive analysis

## Project Context

Completed as part of the MyFirstHack SOC Analyst practical learning roadmap.

All security testing was performed in an authorized lab environment.