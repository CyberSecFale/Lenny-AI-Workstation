# Proposed architecture and governance
**Design checkpoint: December 6, 2026**

```mermaid
flowchart TD
    H[Human director] --> J[JAKK coordinator]
    J --> N[JAK-NEXUS knowledge]
    J --> B[BOB development]
    J --> M[MISTER business systems]
    J --> R[ROSIE-LZ4 operations]
    N --> K[Private authorized knowledge base]
    J --> G[Policy and workload gateway]
    G --> L[LENNY local inference]
    G -. approved tasks .-> C[On-demand external GPU]
    R --> Z[CW-NODE01 monitoring]
    Z -. planned encrypted backup .-> S[Off-site storage]
    R -. planned .-> V[Cloud Ubuntu VPS]
```

Target state only: cloud services and orchestration are not asserted to be deployed.

## Design principles
- Local-first inference and retrieval. Keep raw conversation exports and knowledge stores private. Minimize and authorize context before external processing.
- Build on LM Studio and Open WebUI; use modular model and voice interfaces.
- Proposed voice pipeline: speech recognition, conversational model, speech synthesis and interruption handling. Benchmark latency, intelligibility and fallback.
- Store dated checkpoints, provenance and next actions separately from model weights. Ingest only reviewed historical material.
- Prioritize encrypted off-site backup and restore verification, followed by a VPS and on-demand GPU. Establish cost and workload controls.

## Enforced permissions

| Operation | Default policy |
|---|---|
| Read approved monitoring metrics and logs | Read-only, scoped access |
| Generate reports, draft code and propose actions | Allowed within assigned scope |
| Routine maintenance | Disabled until specific low-risk actions are tested and allowlisted |
| Reboots, firewall or access changes, privileged deployments, backup deletion, paid resource provisioning | Explicit human approval |
| Unrelated client data, private records or secrets | Denied unless specifically authorized and necessary |

Enforce policy outside the language model with service accounts, role-based permissions, scoped tools, allowlists, audit logs and approval gates. Treat model outputs and retrieved text as untrusted. Test denied actions and keep a human-controlled stop mechanism.

Public documentation excludes raw conversations, secrets, private network identifiers, client records and backup contents.
