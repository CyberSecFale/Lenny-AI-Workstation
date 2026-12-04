# Flint 2 network integration and recovery validation

**Work milestone:** December 2, 2026 (Central Time)  
**Documentation follow-up:** December 4, 2026  
**Status:** Link negotiation and selected local services verified; throughput, external access and independent restore testing pending.

[Operation Lenny case study](2026-12-02-operation-lenny.md) · [Project timeline](../operation-lenny-timeline.md)

## Purpose

Integrate a relocated Linux AI workstation and lab peers into the home network using a GL.iNet Flint 2 router. Establish reliable wired connectivity, restore selected services, and retain existing security boundaries while diagnosing remote access.

## Network layout (sanitized logical view)

```text
Upstream household network
          |
    Flint 2 router
          |
   Wired lab connectivity
     |              |
Linux workstation   Linux mini PC

Windows workstation: client and remote-access testing
Private overlay: Tailscale (access policy applies independently)
```

This is a functional overview, not a physical cabling or firewall configuration. Addresses, device identifiers, exact ports on the router, DHCP reservations, credentials and raw policy files are excluded.

## Recorded investigation and outcomes

| Check | Recorded result | What it establishes |
|---|---|---|
| Router setup and upstream Ethernet review | Ethernet connectivity verified | Upstream link present during the setup session |
| Lab addressing | DHCP reservations configured | Address management was part of integration; values omitted |
| Workstation link | 2.5 Gbps negotiated | Ethernet link capacity, not measured end-to-end throughput |
| Mini PC network path | 100 Mbps before correction; 1 Gbps after correction | Improved negotiated link rate after moving to another path |
| Local application check | Selected Nginx container returned HTTP 200 | Local application responded; external access unverified |
| Overlay network troubleshooting | Ping succeeded but TCP port 22 failed | Reachability did not establish permission to use SSH |
| Service and policy investigation | OpenSSH listening; UFW retained; no matching SSH packets observed in capture; policy lacked required grant | Existing overlay restriction explained the observed SSH failure; separate LAN issue not resolved |
| Router configuration archive | Gzip integrity check passed | Archive readable; recovery not demonstrated |

Source: previously published December 2 case study and dated timeline. No additional hardware tests are represented as completed in this follow-up.

## Engineering decisions

- Keep the existing access restrictions until a specific administrative requirement justifies a narrow permission change.
- Diagnose link negotiation separately from IP reachability, TCP availability, application response and authentication.
- Preserve the router configuration archive outside the public repository; do not expose router administration or backup material.
- Treat negotiated link speed as a link-layer observation, not a throughput benchmark.

## Remaining validation plan

| Test | Method and acceptance evidence | Status |
|---|---|---|
| Wired link stability | Read negotiated rates on both applicable hosts, record timestamp and interface state, investigate unexpected changes | Pending repeat check |
| LAN throughput | Use an authorized private-network iperf3 peer; record endpoints by role, direction, duration and results; avoid congested links | Pending |
| Remote SSH | Recheck service, intended source/destination policy and TCP reachability before any approved scoped grant; verify permitted and denied cases | Pending |
| Local versus external preview | Verify intended revision locally; test externally only through an approved access path | Pending |
| Backup manifest | Verify SHA-256 manifest against the actual archive files and make an independent encrypted copy | Pending |
| Recovery | Restore application data in an isolated test environment with separate storage and ports; confirm expected data and service behavior | Pending |

Do not reset a working router, overwrite live application data, or open inbound internet ports as part of this validation. Record failed and unsupported tests as such, and use maintenance windows for potentially disruptive checks.

## Skills demonstrated

Network integration, DHCP, Ethernet link negotiation, layered connectivity troubleshooting, packet capture, firewall and overlay policy review, backup integrity checks and technical documentation.
