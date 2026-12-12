# SAMMY–LZ4 — Second Shift: Bringing a Mobile AI Prototype to Life

**Report 002 · December 11, 2026 · Central Time**  
**Project owner and technical implementer:** Bobby Falero · FALE Network Solutions  
**Status:** Working proof of concept; further reliability and security validation pending.

Yesterday I selected and named the first mobile test device. During today's second shift I turned that idea into a working browser-based mobile interface for my monitoring and self-hosted conversational AI infrastructure.

SAMMY stands for **Synchronized AI Multimodal Mobility sYstem**. It is the mobile interface within LZ4, not a competing AI agent identity. This implementation uses existing hardware and software rather than the native Android app and cloud voice API proposed in [Report 001](2026-12-10-beginning-stages.md). Those remain possible future development paths.

## Implemented architecture

```mermaid
flowchart LR
    S["SAMMY · Galaxy A16 · 5G"] --> V["Private Tailscale network"]
    V --> Z["Infrastructure server · Nginx / Zabbix"]
    V --> H["LENNY · Private HTTPS Serve"]
    H --> W["Open WebUI · Docker · loopback binding"]
    W --> M["LM Studio · local model inference"]
    W <--> C["Shared chat history"]
    D["LENNY desktop browser"] --> W
    D --> K["Kokoro.js · browser speech"]
```

*Logical diagram of the tested implementation. Network addresses, endpoint names, and unrelated services are intentionally omitted. Desktop browser speech is not a centralized voice service.*

## Device preparation

The Galaxy A16 5G has 128 GB storage and 4 GB physical RAM. I removed unused applications, excluded Tailscale from Samsung memory cleanup, set its battery mode to unrestricted, and retained the existing 4 GB RAM Plus configuration. A Zabbix home-screen shortcut provides one-touch monitoring access.

| Resource | Before | After |
|---|---:|---:|
| Storage used | 41.3 GB | 39.5 GB |
| Storage available | 86.7 GB | 88.5 GB |
| RAM usage | 2.7 GB | 2.8 GB |
| RAM Plus | 4 GB | 4 GB |

Storage recovered: **1.8 GB**. These snapshots do not demonstrate a RAM performance improvement. Cellular VPN access remained functional after cleanup.

## Incident investigation and resolution

| Incident | Diagnostic evidence | Corrective action and result |
|---|---|---|
| Zabbix inaccessible over VPN | Local access worked; Nginx listened only on LAN; peer ping passed; TCP web test failed; SSH passed; packet capture observed no matching mobile traffic | Backed up configuration, added a specific VPN listener, validated and reloaded Nginx. Added a narrowly scoped Tailscale grant for the mobile and administration clients. Windows TCP test and mobile authenticated dashboard access then passed. |
| Workstation SSH timeout | LAN and VPN ping passed; SSH service listening; UFW default incoming deny with no matching LAN SSH rule | Authorized the Windows administration workstation specifically for LAN SSH; login succeeded. VPN SSH authorization remains separate. |
| Open WebUI model list empty | Local model API responded; container-to-host request timed out; Docker container address differed from UFW's authorized source | Added a rule for the current container address, verified model discovery, and removed the obsolete permission. Six model entries returned, including one embedding model. UFW remained active. |
| Robotic desktop voice | Default voice sounded robotic; Kokoro browser settings did not produce expected playback in Firefox | Selected Kokoro.js q8 and Bella in an alternative Chromium-based browser. Natural speech playback verified by operator. Firefox behavior remains unresolved. |
| Voice conversation control conflict | Unexpected interaction while manual communication control was active | Operator toggled the small communication control and confirmed normal two-way dialogue. Exact internal mechanism not independently verified. |

## Private AI deployment

I retained Open WebUI's loopback-only Docker port binding, checked its local HTTP response, and configured a separate private Tailscale Serve HTTPS endpoint with restricted client access. Existing unrelated public proxy configurations were preserved; external regression testing remains pending. No public AI endpoint was created.

The model server was started on LENNY and its API checked locally before testing Docker connectivity. The first mobile conversation used **Meta Llama 3.1 8B Instruct (Q4_K_M)**. An initial structured response was followed by a natural-language response after a revised prompt. Model identity and project-specific knowledge require explicit configuration; generated self-descriptions are not authoritative.

## Verified acceptance results

| Test | Outcome |
|---|---|
| Zabbix mobile login and navigation | Pass |
| Cellular-only VPN application access | Pass, operator verified |
| Private HTTPS AI login over 5G | Pass |
| Container-to-model API access | Pass |
| Mobile natural-language inference | Pass |
| Mobile speech input, playback and two-way conversation | Pass, operator verified |
| Mobile chat retrieved and continued on LENNY | Pass |
| Desktop Kokoro natural voice and conversation | Pass, operator verified |
| Return synchronization from desktop to phone | Not yet explicitly verified |
| Automatic live audio handoff, screen-lock and reconnect | Not tested |

## Visual evidence and demonstration

The original device photographs, terminal outputs, and browser captures are retained privately. Public evidence is limited to the logical architecture above and sanitized observations; no raw account screens, private conversation history, network addresses, device identifiers, or client material are included. A short demonstration video is planned using harmless test prompts, cropped screens, and hidden notifications.

## Next engineering checkpoint

- Establish stable Docker addressing and verify model-server startup and reboot persistence.
- Review infrastructure firewall posture, monitoring HTTPS and access policies.
- Verify existing public services externally without modifying their configuration.
- Complete return synchronization, reconnect, screen-lock and battery tests.
- Evaluate centralized speech synthesis, speech-recognition privacy and consistent agent voices.
- Develop agent identities, visual interaction and explicit session handoff before attempting automatic transitions.

## Related work

- [SAMMY–LZ4 project overview](../README.md)
- [Report archive](README.md)
- [Operation LENNY](../../case-studies/2026-12-02-operation-lenny.md)
- [FNS Home Unified Lab](https://github.com/CyberSecFale/FALE-Home_Unified_Lab)
- [December 11 engineering log](https://github.com/CyberSecFale/FALE-Home_Unified_Lab/blob/main/docs/daily-logs/2026-12-11.md)

**Conclusion:** Existing infrastructure now supports a working mobile monitoring and conversational AI proof of concept. Shared chat history is demonstrated; uninterrupted live-session mobility and production readiness are not claimed.
