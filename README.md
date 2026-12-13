# Lenny AI Workstation

**Linux infrastructure · Local AI · Network troubleshooting**

A practical engineering record of my Ubuntu development workstation: how I configure it, investigate failures, recover services, and verify results.

[Case study](docs/case-studies/2026-12-02-operation-lenny.md) · [Project timeline](docs/operation-lenny-timeline.md) · [Portfolio](https://github.com/CyberSecFale/cybersecurity-portfolio) · [LinkedIn](https://www.linkedin.com/in/bobbyfalero)

---

## Featured project | Operation Lenny

| Project record | Detail |
|---|---|
| Owner | Bobby Falero · FALE Network Solutions |
| Transition period | **November 24–December 2, 2026 · six workdays** |
| Recovery milestone | December 2, 2026 |
| Documentation updated | December 3, 2026 |
| Recorded times | Central Time · America/Chicago |
| Status | Core services restored; recovery validation continues |

Operation Lenny began at my previous workspace and progressed through preparation, shutdown, equipment relocation, home network integration, and service recovery. The December 2 session completed the main home deployment and recovery milestone within that longer transition.

**[Read the technical case study →](docs/case-studies/2026-12-02-operation-lenny.md)**  
**[Follow the dated milestone record →](docs/operation-lenny-timeline.md)**

## Featured design milestone | FNS Private Hybrid AI Ecosystem

**December 6, 2026 · Design and planning**

A proposed private-first, human-governed AI ecosystem built on Operation LENNY. Five specialized agent identities—JAKK, JAK-NEXUS, BOB, MISTER and ROSIE-LZ4—coordinate knowledge, software, business systems and infrastructure under human direction.

[Explore the agent identities](docs/ai-ecosystem/README.md) · [Architecture and governance](docs/ai-ecosystem/architecture.md) · [Implementation roadmap](docs/ai-ecosystem/roadmap.md)

Agent identities and roles are documented; artwork upload, orchestration, cloud integration and acceptance testing remain pending.

## Sammy-LZ4 | Mobile AI continuity research

**December 11, 2026 · Second Shift — working proof of concept**

SAMMY–LZ4 (Synchronized AI Multimodal Mobility sYstem) repurposes a Samsung Galaxy A16 as a private mobile monitoring and AI interface. 5G access, local inference, two-way voice and mobile-to-desktop shared conversation history are verified.

**[Explore Sammy-LZ4](docs/sammy-lz4/README.md)** · [Beginning-stages report](docs/sammy-lz4/reports/2026-12-10-beginning-stages.md) · [Report archive](docs/sammy-lz4/reports/README.md)

**[Second Shift — Bringing a Mobile AI Prototype to Life](docs/sammy-lz4/reports/2026-12-11-second-shift.md)** · Native app, return synchronization, automatic handoff and production reliability tests remain pending.

### December 12, 2026 | Second Shift — Mobile monitoring and NOC dashboards

I validated SAMMY's ICMP outage and automatic recovery and completed desk and LG wall-display dashboards with active problems, CPU/memory readings, and history graphs. Network and additional-endpoint collection and the honeypot remain pending; a SAMMY-specific alert email is not yet verified.

**[Read Report 003 and view the dashboard screenshot](docs/sammy-lz4/reports/2026-12-12-second-shift-noc-dashboard.md)**

### December 10, 2026 | Live incident response and recovery

Zabbix swap warning and operator-reported latency prompted Linux and Firefox diagnostics. Sequential memory optimization recovered 13.9 GiB of reported used RAM; residual lag led to a confirmed NVIDIA driver/library mismatch. A controlled kernel restart restored matching drivers, container services and normal responsiveness, verified by the operator and independent monitoring. No hardware purchase required.

[Browser resource optimization](https://github.com/CyberSecFale/FALE-Home_Unified_Lab/blob/main/docs/case-studies/2026-12-10-browser-memory-optimization.md) · [NVIDIA remediation and recovery](https://github.com/CyberSecFale/FALE-Home_Unified_Lab/blob/main/docs/case-studies/2026-12-10-nvidia-driver-recovery.md) · [Daily engineering log](https://github.com/CyberSecFale/FALE-Home_Unified_Lab/blob/main/docs/daily-logs/2026-12-10.md)

## Verified outcomes

| Area | Result | Practical limit |
|---|---|---|
| Workstation network | 2.5 Gbps negotiated link | Throughput benchmark pending |
| Mini PC network | Corrected path; 100 Mbps → 1 Gbps negotiated link | Link capacity, not measured application speed |
| Docker services | Selected applications restored; local HTTP checks passed | External preview access needs verification |
| Local AI | 8B and 14B model execution supported by local API and GPU evidence | Complete assistant routing and retrieval checks pending |
| Access controls | Investigated SSH failure with service checks, packet capture, and policy review | Proposed permission change deferred |
| Backups | Configuration export and archive readability checked | Independent copy and restore testing pending |

## Technical environment

| Layer | Components |
|---|---|
| Compute | Ryzen 9 5950X · 32 GB RAM · RTX 4070 Ti SUPER 16 GB |
| Operating systems | Ubuntu workstation; Windows and Linux lab peers |
| Applications | Docker · Nginx · Open WebUI · LM Studio |
| Connectivity | Flint 2 router · Ethernet · Tailscale |
| Administration | OpenSSH · UFW · terminal diagnostics · GitHub |
| Research | Local models, voice interaction, and assistant workflows |

## Documentation

| Resource | What it covers |
|---|---|
| [Operation Lenny case study](docs/case-studies/2026-12-02-operation-lenny.md) | Problem, investigation, decisions, outcomes, and limits |
| [Project timeline](docs/operation-lenny-timeline.md) | November 24 start, earlier move milestones, and December 2 session times |
| [Flint 2 network integration](docs/case-studies/2026-12-02-flint2-network-integration.md) | Network-path correction, link evidence, SSH policy diagnosis, and remaining recovery validation |
| [Sammy-LZ4 reports](docs/sammy-lz4/reports/README.md) | Mobile voice prototype planning, proposed continuity, and future device tests |
| [Original workstation setup](docs/Day-1-Setup.md) | Earlier foundation work, retained as project history |
| [Core stack](docs/core-stack.md) | Earlier stack documentation |
| [Boot sequence](docs/boot-sequence.md) | Earlier startup notes |
| [Dated lab notes](docs/daily-logs/) | Prior verification and development records |
| [JAK voice research](JAK/README.md) | Assistant and voice-pipeline experiments |
| [System logs](logs/) | Earlier system-verification records |
| [Screenshots](screenshots/) | Existing visual records |

Earlier records describe the configuration at the time they were written. The dated Operation Lenny case study describes the December 2 recovery milestone.

## Next engineering steps

- Complete configuration inventories and checksum verification.
- Make an independent encrypted backup and run an isolated restoration test.
- Validate assistant routing, knowledge retrieval, and resource allocation.
- Verify external preview access and measure network throughput.
- Continue voice-pipeline and startup-automation work as separate milestones.

## Documentation standard

I distinguish observations from hypotheses and completed checks from pending work. Work dates and recorded times are separate from publication dates. New public documentation omits private network addresses, credentials, client information, and backup contents.

**Bobby Falero** · FALE Network Solutions  
[GitHub profile](https://github.com/CyberSecFale) · [LinkedIn](https://www.linkedin.com/in/bobbyfalero)
