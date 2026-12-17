# Operation LENNY — Monitoring expansion, service automation and verified recovery

**FALE Network Solutions · December 16–17, 2026 · Central time**  
**Bobby Falero · Owner, lead technician and lab systems administrator**

I spent a 14-hour, 50-minute session window (10:09 AM December 16 to 12:59 AM December 17) expanding the way I monitor my lab, testing automatic service-request printing and building a recovery path for my Windows workstation. This is an engineering and research record, not a claim of continuous billable hours. I directed the work, executed and inspected the live changes, and made the operational decisions. AI-JAKK helped with research, diagnostic reasoning, scripting and documentation; vendor manuals provided the technical references.

## 1. From host monitoring to network visibility

I expanded my Zabbix 8.0 NOC display in stages. The earlier host-status artwork and mobile-terminal monitoring remained in place. I first added a gateway ICMP card, then separate gateway and two public Internet target cards, and finally a switch row that distinguishes available telemetry from an unmanaged device with no direct telemetry. The versioned imports and previews were checked separately before testing the live map and wall dashboard. Preview values were illustrative, not production measurements.

```mermaid
flowchart LR
  G[Gateway] --> S[Access switching]
  S --> U[Unmanaged switching]
  U --> T[Monitored switch]
  G -. ICMP .-> Z[Zabbix NOC]
  S -. ICMP .-> Z
  T -. ICMP and SNMP .-> Z
  I[Internet test targets] -. ICMP .-> Z
  E[Workstations and mobile endpoint] -. Host metrics or reachability .-> Z
```

*Conceptual topology only; private addressing, cabling details and credentials are intentionally omitted.*

I verified the monitored switch's system name, uplink operational status, speed (1 Gbit/s), and management uptime. The device's legacy SNMP implementation limits what is safely available. I used read-only polling, and noted that its security limitations warrant a controlled management network and stronger protocol where supported. Uptime arrived as hundredths of a second; a 0.01 multiplier converted it to seconds with whole-second truncation. The map warns that a last value can be stale when a device becomes unreachable; it does not independently establish freshness. A status badge describes active trigger state, not a blanket guarantee that a host is healthy.

### Controlled latency investigation

I investigated a high-response-time alert rather than simply loosening its threshold. I ran a 30-packet test against the monitored switch, then simultaneous 60-packet tests against three LAN targets.

| Endpoint role | Samples | Min (ms) | Avg (ms) | Max (ms) | Loss |
| --- | ---: | ---: | ---: | ---: | ---: |
| Gateway | 60 | 0.213 | 0.709 | 1.819 | 0% |
| Access switch | 60 | 1.496 | 2.066 | 3.117 | 0% |
| Monitored switch | 60 | 3.680 | 47.007 | 300.059 | 0% |

```mermaid
xychart-beta
  title "Monitored switch: 30 individual ICMP replies"
  x-axis "Probe sequence" [1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,23,24,25,26,27,28,29,30]
  y-axis "Response (ms)" 0 --> 300
  line [3.74,3.74,4.19,3.66,4.50,4.31,3.89,35.2,75.4,119,159,203,240,282,4.20,3.79,4,4.19,3.86,4.09,4.35,4.39,4.22,4.56,3.74,3.88,3.74,4.24,4.21,4.02]
```

The 30-probe summary was 3.661 / 40.174 / 281.555 ms (min/average/max) with no loss. The large rise over probes 8–14 followed by a return to about 4 ms is evidence of intermittent delay in the switch's replies, not proof of a forwarding-path fault. The comparative check showed stable responses from the other two targets, and four ingress/egress error/discard counters at the monitored uplink returned zero at the sampled instant. I have not established a root cause; a forwarding throughput/latency test, counter trends, and dedicated alert thresholds remain follow-up work. The high ICMP response-time alert later cleared in the displayed problem list.

## 2. Controlled automatic work-order printing

I continued the prior shift's manually printed intake test. I verified the queue was accepting, the printer was idle, the worker timer was active, and the earlier ticket was closed/skipped. I explicitly enabled automatic printing only for future validated requests and waited for the worker's status refresh to show it enabled.

```mermaid
flowchart TD
  A[Website service request] --> B[Owner notification]
  B --> C[Mailbox reader and validation]
  C -->|Ambiguous request| R[Manual review and monitoring alert]
  C -->|Validated repair| T[Ticket and PDF]
  C -->|General inquiry| M[Separate route]
  T -->|Automatic printing enabled| Q[CUPS print queue]
  Q --> P[Physical printer]
  C --> Z[Zabbix operational counts]
  Q --> Z
```

My first live submission was accepted by the website, but it did not print. The processing record classified its service selection as mixed or ambiguous and held it for review. I inspected the route and the validation code rather than forcing it through the printer. The hold was resolved separately; that operation does not transform the original message into a repair ticket or send a print job.

A later controlled repair request generated a second ticket, reached the explicit printer queue and began physically printing after **48.6 seconds**, as I observed. CUPS subsequently listed the associated job among completed jobs. The worker recorded one accepted dispatch. That is evidence of the path working once under the tested conditions, not proof that every future submission will print or that email delivery and appointment scheduling have been fully verified. I retained the review gate. I still need to verify duplicate prevention across additional cycles, the closed state of the second test, status recovery after review, and a separate test of problem/recovery mail delivery. A requested appointment is not a confirmed booking.

## 3. Alert triage turned into a recovery exercise

The operations display showed two Linux installed-package-count changes and one unencrypted Windows system-volume alert. I checked package-manager history on both Linux machines. Recent manual installs and automatic updates provided plausible legitimate explanations; the package-count events did not by themselves demonstrate an incident. I did not assume the events were closed just because the installations were understood.

On Windows I confirmed Device Encryption was off, the drive was fully decrypted, the TPM was present and ready, Secure Boot was enabled, and system information reported the prerequisites were met. Windows Home supported the available Device Encryption option. I did not enable it yet: important data existed only on this workstation, so I prioritized recoverability.

## 4. Encrypted backup with a verified restore

I installed restic on Windows and prepared a dedicated restricted SFTP account on my Linux backup host. I isolated the account to its backup area, disabled shell/forwarding and password authentication for it, validated the SSH configuration before applying it, checked existing administrator access remained unaffected, and verified server identity. I tested directory creation and removal through SFTP. I resolved two failed key-unlock attempts by generating and independently validating a third passphrase-protected key. The SSH key passphrase and repository encryption password have distinct purposes; neither is recorded in this public report.

```mermaid
flowchart LR
  W[Windows workstation] --> V[VSS snapshot]
  V --> B[restic: encrypted file backup]
  B -->|Key-based SFTP| S[Restricted Linux backup repository]
  S --> I[Repository integrity check]
  S --> R[Restore to separate test directory]
  R --> H[Compare SHA-256 file hashes]
```

| Acceptance check | Observed result |
| --- | --- |
| Test file | 41 bytes restored; original and restored SHA-256 hashes matched |
| Priority backup | 4,232 files; 1,469 directories; 10.112 GiB processed in 10m 55s; exit 0 |
| Repository validation | 2 snapshots, 3 index files, 585 data packs read; no errors; 1m 27s data-read stage |
| Actual workspace recovery | 12 files, 6.382 MiB; exit 0; 12 original and 12 restored content hashes matched |
| Broader overnight backup | In progress at cutoff: 616.377 GiB in scope; 8.077 GiB processed, 1.31%, zero errors at that checkpoint |

The hash comparison checked the multiset of file contents, not a complete metadata or path-by-path audit. The overnight backup expanded coverage to installed software, user profiles and application data, but excluded Windows system files and selected temporary/cache directories. It is not a bare-metal system image or an offsite copy. I verified that the workstation would not automatically sleep on AC power, and checked server capacity before starting. The in-progress transfer is not a saved, validated extended snapshot yet. I will not enable encryption until I have verified that result and confirmed recovery-key access.

## 5. Handoff and learning outcomes

- Verify the overnight backup exit code, snapshot, scope, errors and available destination capacity; run a new full data integrity check and a representative restore.
- Arrange independent offsite or offline protection and design scheduled backups with secure credential handling, retention, monitoring and storage limits. The current job is interactive.
- Finish the Windows encryption change only after recovery readiness; confirm protection status and Zabbix recovery rather than hiding the trigger.
- Continue switch telemetry and controlled forwarding tests; extend port statistics and dedicated uplink alerts without treating an unmanaged device as monitored.
- Recheck intake review, print state, duplicate handling and alert delivery. Do not infer a confirmed appointment or customer authorization from a request.
- Preserve evidence privately and avoid publication of infrastructure secrets, private host addresses, device identifiers, customer contact information, ticket IDs, mailbox records or raw screenshots.

### Technical references

- [Zabbix simple checks](https://www.zabbix.com/documentation/current/en/manual/config/items/itemtypes/simple_checks) and [item preprocessing](https://www.zabbix.com/documentation/current/en/manual/config/items/preprocessing)
- [RFC 2863, Interfaces Group MIB](https://www.rfc-editor.org/info/rfc2863/)
- [OpenSSH sshd_config manual](https://man.openbsd.org/sshd_config.5)
- [restic backup documentation](https://restic.readthedocs.io/en/stable/040_backup.html), [repository checks](https://restic.readthedocs.io/en/stable/045_working_with_repos.html), and [restoring snapshots](https://restic.readthedocs.io/en/stable/050_restore.html)
- [Microsoft Device Encryption](https://support.microsoft.com/en-us/windows/security/encryption/device-encryption-in-windows) and [sleep idle timeout](https://learn.microsoft.com/en-us/windows-hardware/customize/power-settings/sleep-settings-sleep-idle-timeout)

[Return to the daily engineering log](https://github.com/CyberSecFale/FALE-Home_Unified_Lab/blob/main/docs/daily-logs/2026-12-16.md)

*I led the lab, made all configuration and operational decisions, executed the changes, reviewed terminal evidence and verified physical output. AI-JAKK assisted as my research, troubleshooting and documentation partner. Measurements are from my own observed tests; the overnight job remains in progress as of the reporting cutoff.*
