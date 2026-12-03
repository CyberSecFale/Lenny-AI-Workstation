# Operation Lenny
*Linux home lab transition, service recovery, and access-control troubleshooting*

**Author:** Bobby Falero | FALE Network Solutions  
**Project period:** November 24–December 2, 2026 · six workdays  
**Detailed recovery session:** December 2, 2026  
**Published:** December 3, 2026  
**Time zone:** America/Chicago (CST for these dates)  
**Project type:** Personal home lab  
**Status:** Core services restored; recovery testing and follow-up validation remain open.

[Project overview](../../README.md) · [Dated timeline](../operation-lenny-timeline.md)

## Overview

Operation Lenny developed across six workdays, beginning November 24 at my previous workspace and continuing through the December 2 home deployment and recovery session. Preparation, shutdown, physical relocation, and recovery happened in stages. December 2 is the detailed technical milestone documented below; it is not the start date or the entire duration of the project.

I relocated my Linux development and local AI workstation to my home lab, integrated it into a downstream routed network, and restored selected services. I verified network links, container availability, hardware detection, and local model execution while preserving existing access controls.

This case study summarizes my recorded checks. It is a self-documented project, not an independent audit or a claim of production-scale experience. AI assisted with diagnostic suggestions and documentation; I performed the physical work and commands, reviewed results, and retained responsibility for decisions.

## Environment

| Component | Purpose |
|---|---|
| Ubuntu workstation; Ryzen 9 5950X, 32 GB RAM, RTX 4070 Ti SUPER 16 GB | Linux development and local AI inference |
| Windows workstation | Client connectivity and remote-access testing |
| Linux mini PC | Additional lab node |
| GL.iNet Flint 2 with upstream household router | Downstream routed lab network |
| Docker, Nginx, Open WebUI | Selected application services |
| LM Studio | Local model serving |
| Tailscale, OpenSSH, UFW | Private connectivity and access controls |

Device addresses, account identifiers, client information, raw configurations, and backup contents are omitted.

## December 2 recovery results

| Area | Work performed | Recorded outcome |
|---|---|---|
| Network | Integrated the lab router, traced uplinks, and configured DHCP reservations | Linux workstation negotiated 2.5 Gbps |
| Mini PC connectivity | Moved the node to a different network path | Negotiated link increased from 100 Mbps to 1 Gbps |
| Service recovery | Inspected Docker and started the required Nginx preview container | Local HTTP 200; unrelated paused development services stayed stopped |
| Local AI | Tested the LM Studio API and correlated inference with GPU processes | Local 8B and 14B model execution observed |
| Agent configuration | Retested three custom assistant configurations and exported their settings | Responses observed; exported JSON parsed |
| Backups | Archived Open WebUI data and retained the router configuration archive | Gzip integrity checks passed; restoration testing remains pending |

Negotiated link rates describe connection capacity. I did not measure end-to-end throughput or demonstrate a tenfold application-performance improvement.

## Troubleshooting example: ping succeeds, SSH fails

**Symptom:** The Windows workstation could ping the Linux workstation through the private overlay network, but TCP port 22 tests failed.

**Investigation:**

1. Confirmed OpenSSH was active and listening.
2. Inspected UFW; the firewall remained enabled.
3. Captured traffic on the overlay interface. No matching SSH packets appeared during the observed capture.
4. Checked Tailscale preferences: networking was enabled, Shields Up was disabled, and Tailscale-managed SSH was disabled.
5. Reviewed the access policy. It contained no grant for this workstation-to-workstation SSH connection. A policy regression test also expected that connection to be denied.

**Finding:** The missing grant explained the overlay SSH failure. The regression test recorded the intended restriction; it was not itself a firewall rule. This finding did not independently resolve the separate LAN SSH failure.

**Decision:** I deferred the proposed narrow permission change and retained the existing restrictions. Once the router archive was available locally, I copied it into the backup directory and verified gzip integrity.

**Lesson:** Successful ping does not establish that a service port is permitted. Inspect service state, traffic, and access policy before changing controls.

## Local AI validation

A responding chat interface did not establish which machine ran the model. I checked backend connections, queried the local model API from the host and container, and used GPU process evidence to support local execution.

An 8B model completed a response after increasing the token budget. A 14B model also produced a local response. One assistant initially failed to load its model; after unloading the larger model and loading its original 8B base, it responded successfully. Memory contention was a plausible cause, not a proven diagnosis.

All three custom assistants responded, but complete knowledge retrieval, backend routing for every response, and all instruction settings were not fully validated.

## Backup work and limits

- Exported three assistant configurations and checked JSON readability.
- Briefly stopped Open WebUI, archived its persistent data, and restarted it.
- Confirmed the archive included its database and passed gzip testing.
- Created a SHA-256 manifest; a subsequent manifest recheck was not recorded.
- Restricted the router backup's file permissions and passed its gzip test.

Archive readability is not proof of successful restoration. An independent encrypted copy and isolated restore test remain follow-up work.

## Next steps

- Complete system, Docker, model-server, and access-policy inventories.
- Recheck the checksum manifest and make an independent encrypted backup.
- Restore Open WebUI in an isolated test environment.
- If needed, apply and validate a narrowly scoped SSH grant.
- Verify external preview access and intended website revision.
- Validate assistant knowledge retrieval and backend routing.
- Measure actual throughput and perform broader hardware testing.

## Skills demonstrated

Linux and Windows diagnostics; DHCP and link negotiation; Docker service recovery; packet capture; access-policy review; backup handling; GPU inference verification; and technical documentation.

## Evidence boundary

The project period reflects my confirmed November 24 start and six workdays of transition activity. The technical recovery results are based on my private December 2 work record; the linked timeline includes earlier session notes. Raw screenshots, private reports, network policies, configuration exports, and backup archives are intentionally excluded. Sanitized evidence may be added after review.

