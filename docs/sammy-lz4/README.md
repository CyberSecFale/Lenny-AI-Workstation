# Sammy-LZ4

**FALE Network Solutions · Mobile AI continuity research**  
**Started:** December 10, 2026 · **Owner:** Bobby Falero  
**Current stage:** Mobile ICMP monitoring validated and NOC dashboards completed for desk and LG wall displays (December 12, 2026). The browser-based AI proof of concept remains in place; native app development and automatic handoff remain pending.

Sammy-LZ4 is the Android starting point for LZ4: an assistant experience that can continue between a home workstation and the owner's portable devices without requiring the user to explain the discussion again.

**Sammy** is the Samsung Galaxy A16. **LZ4** is the broader continuity and Agent Stage project. This section documents the mobile experiment; it does not rename the existing JAKK, JAK-NEXUS, or ROSIE-LZ4 identities.

[Read the first report](reports/2026-12-10-beginning-stages.md) · [Browse reports](reports/README.md) · [Report template](reports/TEMPLATE.md)

## Latest milestone — Second Shift (December 12, 2026)

**[Read Report 003 — SAMMY Monitoring and the FNS NOC Dashboard](reports/2026-12-12-second-shift-noc-dashboard.md)**

I added agentless mobile reachability, response-time, and packet-loss monitoring, observed a controlled outage and automatic recovery, and completed the NOC layouts for LENNY's curved monitor and the LG wall display. The dashboard includes Active Problems, paired CPU/memory readings, and history graphs for my three computers. SAMMY receives email through my FNS mailbox; SAMMY-specific Zabbix alert delivery remains unverified. Network collection, additional endpoints, and the honeypot remain pending.

## Previous milestone — Second Shift (December 11, 2026)

**[Read Report 002 — Bringing a Mobile AI Prototype to Life](reports/2026-12-11-second-shift.md)**

SAMMY (Synchronized AI Multimodal Mobility sYstem) now accesses Zabbix and LENNY's local AI through Tailscale over 5G. Two-way voice and mobile-to-desktop shared chat continuity were verified. The implemented browser-based path differs from the original native-app proposal below, retained for historical context. Return synchronization and live audio handoff remain pending.

## Starting setup — original planning baseline

| Component | Role | Evidence or status |
|---|---|---|
| Sammy — Samsung Galaxy A16 | First portable test device | Device name and model confirmed by Bobby; exact variant, Android version, and One UI version await inspection |
| Spectrum mobile service | Connectivity away from home Wi-Fi | Active service reported by Bobby; application connectivity has not been tested |
| LENNY | Proposed development workstation | Android development environment and app deployment not yet verified |
| OpenAI voice API | Proposed online voice processing | Official development guides reviewed; account access, credits, model selection, and spending limit remain to be configured |
| iPhone and other owned devices | Later comparison and continuity tests | Included in the project scope; not implemented |
| Agent Stage and compatible glasses | Future home and wearable interfaces | Design goals; specific glasses and integration are not selected |

## First prototype — original proposed native-app path

Build a small Android app with Start Conversation and Stop controls, microphone input, spoken responses, and application-managed conversation checkpoints. A supporting service would manage authentication, API access, and continuity. Its hosting location remains undecided.

The first experiments will check basic voice operation, screen-lock behavior, and recovery after a network change. Device handoff follows those checks. Saved application context must be implemented explicitly; this project does not automatically inherit ChatGPT conversations or account memory.

## Proposed continuity model

```mermaid
flowchart TD
    A["Home Agent Stage"] -. "Later interface" .-> C["LZ4 session service"]
    S["Sammy Android app"] --> C
    I["iPhone comparison"] -. "Later client" .-> C
    G["Compatible glasses"] -. "Future audio connection" .-> S
    C <--> K["Private conversation checkpoints"]
    C <--> O["OpenAI voice service"]
```

All components and connections shown are proposed. Dashed paths are later phases. A network reconnect may create a new API session; the application must restore the relevant saved context. Unsent speech cannot be assumed to survive a disconnect.

## Control and handoff

Start with an explicit command or app control. Later, automatic handoff may be enabled through a standing, revocable permission for selected owned devices. Each transition should check that the destination is connected and ready, then move audio without leaving two devices speaking at once. Loss of a Bluetooth signal alone is not a reliable handoff decision.

The broader Agent Stage vision remains part of LZ4. This checkpoint selects mobile voice as the first practical continuity experiment. No delivery date is set.

## Report milestones — original native-app acceptance plan

| Stage | Required evidence | Status |
|---|---|---|
| 0. Scope and design | Device choice, control model, proposed architecture, and dated report | Documented December 10, 2026 |
| 1. Development setup | Sammy software inventory, development tools, and installed test app | Pending |
| 2. Voice baseline | Repeatable start, reply, interruption, and stop observations | Pending |
| 3. Mobile reliability | Screen-lock results, reconnect behavior, context retention, and resource measurements | Pending |
| 4. Device comparison | Equivalent scenarios on Sammy and iPhone or another owned client | Pending |
| 5. Home handoff | Explicit transfer, destination readiness, and one active audio output | Pending |
| 6. Wearables and automation | Device compatibility, opt-in handoff, and failure recovery evidence | Future research |

## Documentation practice

Each dated report records the goal, completed work, evidence, unresolved questions, and next step. Include a labeled diagram or relevant screenshot; distinguish a proposed design from execution evidence. Keep private conversation contents, credentials, device identifiers, and private network details out of public reports.

[Parent project](../../README.md) · [FNS AI ecosystem](../ai-ecosystem/README.md)

*Project direction: Bobby Falero. Documentation prepared with AI-JAKK.*
