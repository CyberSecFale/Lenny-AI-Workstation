# Second Shift — SAMMY Monitoring and the FNS NOC Dashboard

**Report 003 · Work date: December 12, 2026 · America/Chicago**  
**Project owner and technical implementer: Bobby Falero · FALE Network Solutions**  
**Status: Mobile ICMP monitoring validated; desk and LG wall-display layouts completed.**

I closed this session with a working NOC-style dashboard for my home lab. I brought SAMMY–LZ4 into the monitored device overview, added resource readings and history for my three computers, and adjusted the presentation for both LENNY's 32-inch curved monitor and the LG wall monitor/TV.

This report brings together the day's mobile monitoring validation and the evening dashboard work. “Second Shift” is my session label, not a claim of measured labor hours.

## Goal and outcome

My earlier overview showed the equipment, but I wanted operational information that I could read quickly: active problems, current CPU and memory utilization, historical behavior, and SAMMY's connectivity. I kept the device artwork and added native Zabbix widgets around it.

| Component | Completed result |
|---|---|
| Beelink / cw-node01 | Monitoring-server panel, CPU and memory values, and history series |
| LENNY | Workstation panel, CPU and memory values, and history series |
| CW001 | Windows workstation panel, CPU and memory values, history series, and visible active problems |
| SAMMY–LZ4 | Mobile panel plus separate reachability, response-time, and packet-loss tiles |
| Displays | Desk layout and separate LG wall-display layout adjusted and reviewed on their actual screens |

## Mobile monitoring configuration and validation

I used agentless ICMP checks for the Galaxy A16 over my private Tailscale network. The mobile template collects ping reachability, average response time, and packet loss every 60 seconds with a 3-second timeout.

| Measurement | Zabbix item key | Meaning |
|---|---|---|
| Reachability | `icmpping[,,,,3000]` | Latest collected result: 0 = Down, 1 = Up |
| Response time | `icmppingsec[,,,,3000,avg]` | Average ICMP response time; stored in seconds and displayed with suitable units |
| Packet loss | `icmppingloss[,,,,3000]` | Percentage of lost ICMP packets |

The informational outage trigger requires ten consecutive failed collected checks. It recovers automatically when a successful check breaks that condition. This is a sample-count condition, not a guaranteed ten-minute wall-clock timer. High-response-time and packet-loss warning triggers were disabled for this mobile configuration; their measurements remained enabled.

I exercised a controlled loss of mobile connectivity and reconnection. Reachability changed to Down and returned to Up. The recorded problem event ran from **16:05:22 to 16:09:22 Central Time**, with automatic recovery. Those four minutes describe the active event duration, not the complete disconnected interval or detection delay.

**Email clarification:** SAMMY receives email through my FNS mailbox. That establishes email access on the device. I have not documented delivery of a SAMMY-specific Zabbix outage/recovery notification to that mailbox. Earlier infrastructure email-alert testing is separate evidence.

## Dashboard implementation

I added an **Active Problems** widget and arranged the resource values consistently:

| Row | Left tile | Right tile |
|---|---|---|
| LENNY | CPU utilization | Memory utilization |
| Beelink | CPU utilization | Memory utilization |
| CW001 | CPU utilization | Memory utilization |

Under those readings, I added CPU History and Memory History graphs with one series per computer. I used the same host colors in both graphs: yellow for LENNY, teal for Beelink, and purple for CW001. The graphs use lines with width 2 and no area fill. The reviewed view covers the last hour.

Beelink appears as **Zabbix server** in the item selector and graph legend; the dashboard title identifies its physical role as BEELINK / cw-node01.

The map retains four device panels and live trigger badges. SAMMY also has three large bottom widgets for reachability, response time, and packet loss. I centered and balanced these bottom tiles during the final cleanup.

## Display fitting and corrective work

The desktop arrangement did not fit the LG wall display cleanly on the first attempt. I reviewed the dashboard on both screens and adjusted widget positions and sizes for the actual viewing areas.

A temporary map-height and background-scaling change exposed older artwork around the overlays. I restored the map to **2400 × 1350 with proportional background scaling**, then adjusted the dashboard widget frame to remove the excess gray space while preserving a narrow border.

I used a separate LG wall-display layout so I could fit the TV presentation independently. I completed the final alignment on both the LG wall monitor/TV and LENNY's 32-inch curved display. Some space remains below the LG arrangement for future monitored equipment.

The six resource tiles in the captured layout have their change indicators hidden. That is a display setting; it does not stop collection. The optional arrows compare successive readings and can be restored separately.

## Visual evidence

![Saved FNS dashboard with active problems, paired CPU and memory tiles, history graphs, four device panels, and SAMMY connectivity tiles](../../../screenshots/2026-12-12/second-shift/noc-dashboard-completed.webp)

*Saved dashboard capture from December 12, 2026, approximately 18:27 Central Time. Values are historical readings from that capture, not current telemetry. Later wall-display photographs and my closeout confirmation document the TV fitting and final centering adjustments; those photographs are retained privately because they include surrounding workspace screens.*

## What I verified

| Check | Result and evidence |
|---|---|
| Mobile outage and recovery | Down/Up transitions and an automatically resolved problem event observed |
| CPU and memory collection | Values and timestamps visible for all three computers |
| CPU and memory history | Three plotted series visible in each graph |
| Dashboard persistence | “Dashboard updated” confirmation followed by saved dashboard views |
| Desk and TV presentation | Screenshots, wall-display photographs, and final operator confirmation |
| Final small alignment correction | Completed; I centered the bottom SAMMY tiles and adjusted both displays |
| SAMMY mailbox access | Confirmed by me |
| SAMMY-specific Zabbix email delivery | Not verified in this session |

## Operational interpretation and remaining work

CW001's PROBLEM badge remained visible with two listed triggers: an operating-system-description change and a BitLocker policy condition. That badge is a host trigger summary; it does not establish that the computer is offline. CPU and memory data continued to be displayed.

Likewise, SAMMY's badge can remain OK before the ten-failed-check condition is met. Its ping value is the latest collected reachability result. Map refresh and polling are separate, and a no-response RTT value can display as zero. ICMP monitoring does not verify the health of the AI application or uninterrupted voice service.

The network, additional-endpoint, and honeypot sections remain **pending/planned labels**. They are not evidence of deployed monitoring. I can move the SAMMY bottom row later and add actual widgets as those systems come online.

Next work includes:

- Configure and validate network and additional-endpoint collection.
- Test and document a SAMMY-specific Zabbix email notification.
- Review freshness/no-data handling and longer mobile reliability behavior.
- Keep the Dell “Evil One” work in its separate project. I discussed installing a 1 TB NVMe and a server platform, but no hardware upgrade, OS installation, or honeypot deployment is claimed in this closeout.

## References and continuity

- [Previous report — December 11 mobile AI proof of concept](2026-12-11-second-shift.md)
- [Report archive](README.md)
- [SAMMY–LZ4 overview](../README.md)
- [Zabbix 8.0 dashboard documentation](https://www.zabbix.com/documentation/8.0/en/manual/web_interface/frontend_sections/dashboards)
- [Graph widget](https://www.zabbix.com/documentation/8.0/en/manual/web_interface/frontend_sections/dashboards/widgets/graph)
- [Item value widget and change indicators](https://www.zabbix.com/documentation/8.0/en/manual/web_interface/frontend_sections/dashboards/widgets/item_value)

*Hands-on implementation, testing, layout decisions, and final review: Bobby Falero. Documentation assistance: AI-JAKK.*
