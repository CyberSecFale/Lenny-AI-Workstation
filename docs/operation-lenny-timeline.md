# Operation Lenny | Project timeline

**Project period:** November 24–December 2, 2026  
**Work sessions:** Six workdays across this period  
**Published:** December 3, 2026  
**Time zone:** America/Chicago · Central Standard Time (UTC−06:00)

[Project overview](../README.md) · [Technical case study](case-studies/2026-12-02-operation-lenny.md)

## Transition overview

The transition began at my previous workspace on November 24. I completed preparation, service shutdown, equipment relocation, home setup, and service recovery incrementally over six workdays. December 2 was the home deployment and recovery milestone.

The milestone record below does not assign invented activities or working hours to each of the six days. The start date and six-workday scope are owner-confirmed; individual earlier sessions are listed where supporting notes are available.

| Date | Recorded time (CST) | Milestone | Evidence and scope |
|---|---|---|---|
| November 24, 2026 | Not recorded | Transition work began at the previous workspace | Start date confirmed by the project owner |
| November 29, 2026 | Approximately 5:25–5:32 p.m. | Planned the move home and workstation placement | Time of planning messages; preparation continued across separate sessions |
| November 29, 2026 | Approximately 8:40 p.m. | Confirmed application containers were stopped | Time of the supplied terminal-result message |
| November 29, 2026 | Approximately 10:06 p.m. | Confirmed shutdown, disassembly, and equipment secured for relocation home | Time of the completion message, not a transport arrival timestamp |
| December 2, 2026 | See session record below | Integrated the home network, restored core services, tested local AI, and checked backup archives | Detailed daily report and supplied diagnostic evidence |
| December 3, 2026 | Publication date | Prepared the public portfolio and consolidated the timeline | Documentation follow-up; outside the six-workday transition period |

Some earlier messages carry November 30 UTC timestamps. Converted to Central Time, the shutdown and packing confirmations fall on November 29. Source log clock settings were not independently verified; the table uses message timestamps for those confirmations.

## December 2 | Home deployment and recovery

| Recorded milestone (CST) | Work performed | Observed result |
|---|---|---|
| 12:43 p.m. | Router setup and WAN/DHCP review | Upstream Ethernet connection verified |
| Early afternoon; exact time not recorded | Workstation migration, rack-uplink tracing, and mini PC network-path correction | Mini PC negotiated 1 Gbps instead of 100 Mbps |
| Approximately 5:12–6:18 p.m. | Linux workstation installation, network checks, service recovery, and hardware detection | 2.5 Gbps link; local preview HTTP 200; hardware detected |
| Approximately 6:19–8:28 p.m. | Local model API tests, GPU checks, assistant recovery, and configuration export | Local 8B and 14B inference observed; three assistants responded |
| Approximately 10:26–11:24 p.m. | Application and router backups, SSH diagnosis, and file organization | Archive checks passed; router copy recorded around 11:24 p.m. |
| After the final copy; exact time not recorded | Final router archive integrity check | Gzip test passed |

These are observed milestones, not a continuous timesheet. Earlier setup, breaks, and exact shift boundaries were not fully recorded. No total working hours or client billing are inferred.

## Handoff at the recovery milestone

| Completed checks | Follow-up work |
|---|---|
| Network links and core local services verified | Measure actual network throughput |
| Local GPU inference observed | Complete assistant routing and knowledge-retrieval checks |
| Configuration exports and archive readability checked | Make an independent encrypted copy and test restoration |
| SSH restriction traced to overlay policy | Apply and test a narrow grant only if needed |
| Existing preview restored locally | Verify external access and intended content revision |

## December 6 | AI ecosystem design milestone

Following the earlier workstation transition, the five-agent FNS Private Hybrid AI Ecosystem was defined: JAKK, JAK-NEXUS, BOB, MISTER and ROSIE-LZ4. The [design record](ai-ecosystem/README.md) documents intended roles, private-first architecture, approval boundaries and implementation milestones. This is a design checkpoint, not an operational deployment; artwork publication and technical validation remain outstanding.

## Recordkeeping

Future entries should include the work date, time zone, observed milestone, result, and open follow-up. Actual work dates remain separate from documentation and Git commit dates. Raw reports, credentials, network configurations, and private client materials remain outside this public repository.
