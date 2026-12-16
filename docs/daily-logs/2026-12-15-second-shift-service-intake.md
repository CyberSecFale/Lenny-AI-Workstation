# Second Shift — From a repair request to a printed work order

**Operation LENNY · FALE Network Solutions · December 15–16, 2026 · Central time**  
**Bobby Falero · Owner and technical implementer**

I wanted to know whether I could spot a new repair request while I was away from my inbox. For my first test, I used a simulated PlayStation 4 that powered on but displayed no video. A single submission produced a numbered PDF on my Linux server and a matching ticket on my Zabbix display. I printed one copy manually and closed the test.

## Two jobs on two machines

I kept GitHub traffic collection on LENNY and put repair intake on my Beelink server. This lets the server handle incoming requests independently of my desktop session. I kept the customer details in the private work order. The wall display gets operational counts, a ticket reference and service health.

```mermaid
flowchart TD
    G[GitHub traffic] --> L[LENNY collector]
    L --> Z[Zabbix wall display]
    B[B12 intake form] --> C[Customer confirmation]
    B --> M[Owner notification in Gmail]
    M --> R[Beelink intake reader]
    R -->|Counts and status| Z
    R --> T[Local ticket and PDF]
    T -->|Manual print during test| P[CUPS and HP printer]
```

### GitHub traffic

I configured collection every four hours across seven repositories. I verified 44 current metrics, 17 widgets and rotation between dashboard pages every 30 seconds. I kept the original monitoring layout in place.

The graphs show rolling totals. Adding consecutive samples would count the same activity more than once. For a daily comparison, I use completed dates common to all seven repositories. I still need a longer history to evaluate the graphs.

### Repair intake

I found a navigation problem before testing the reader. The main repair buttons led customers back to the service list. I pointed both buttons at the same intake form, published the changes and checked the result on my phone. A separate browser check confirmed both routes.

I replaced the generic project questions with service choices, device and model fields, a problem description and optional appointment preferences. I added a repair policy link and a reminder to keep passwords, PINs and payment details out of the form. The customer email explains that I will follow up before confirming an appointment.

I updated the reader to version 1.1 after 33 offline checks passed. I retained the existing mailbox position, printer settings and ticket history. The reader checks the notification sender and authentication results, then evaluates the service, equipment and policy response before creating a repair ticket. Requests that need a judgment call go to review.

## What the live test established

| Stage | Evidence |
| --- | --- |
| Website | The form displayed my receipt message. I left both scheduling fields blank. |
| Email | I verified the owner notification and the personalized customer copy. Both contained the simulated repair. |
| Server | The worker recorded one repair, one pending ticket and one held print job. The PDF header check passed. |
| Dashboard | The ticket matched the server record. The worker heartbeat advanced between two observations. I saw zero intake, dispatch and worker issues. |
| Printer | I sent the PDF directly through CUPS and checked the printed copy. The application's automatic dispatch counter stayed at zero. |
| Closure | I marked the test closed. The command succeeded. I have yet to verify the refreshed dashboard. |

In a separate local replay of the received messages, the same reader extracted all 13 fields, ignored the customer confirmation and stored only one ticket when given the owner notification twice. That replay checked duplicate handling without submitting a second request through the site.

## Two details that changed my next test

**An empty preference can arrive as text.** The dashboard counted one appointment request because B12 supplied “Not selected” as a time. I reproduced the count locally. I will treat that placeholder as empty and test four cases — neither field, date only, time only and both fields. Only the first should count as zero. No appointment was booked.

**A paper copy and a dispatch receipt answer different questions.** My manual print proved the PDF could reach the printer. The worker still showed one held job because I had bypassed its automatic queue. Closing the test tells the worker to skip that held copy. I will check the refreshed counts before testing automatic dispatch with a controlled request.

I also need to verify the owner notification route and confirm that the work-order alert and recovery emails reach their destination. I left automatic printing paused.

[Return to the FNS daily engineering log](https://github.com/CyberSecFale/FALE-Home_Unified_Lab/blob/main/docs/daily-logs/2026-12-15.md)

*I configured the systems, ran the server checks and verified the physical print. AI-JAKK assisted with research, the authorized test submission, diagnostic replay and documentation.*
