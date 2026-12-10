# Sammy-LZ4 — Beginning stages

**Report 001 · December 10, 2026 · America/Chicago**  
**Project owner:** Bobby Falero · FALE Network Solutions  
**Stage:** Discovery, requirements, and prototype planning  
**Documentation assistance:** AI-JAKK

## Outcome of this checkpoint

The first mobile test device was selected and named **Sammy**, a Samsung Galaxy A16 with active Spectrum mobile service reported by Bobby. Android is the starting platform, with comparison against the iPhone and other owned devices retained in scope.

This checkpoint establishes the experiment and its reporting section. No Sammy-LZ4 app build, installation, API call, or device-test result has been recorded. The architecture below is a proposal.

## Problem and origin

LZ4 aims to keep an assistant conversation available as the owner moves between the home office and portable devices. The home concept is an Agent Stage with distinct visual agent identities. The central requirement is continuity: resume the relevant discussion without repeating the background.

The discussion explored wearable glasses as a portable interface, reducing the need for the earlier idea of hopping between nearby Bluetooth devices. A phone and paired glasses could travel with the owner. Bluetooth may still provide the local audio connection; mobile internet would provide access to an online service. Glasses alone do not supply shared memory or a working handoff.

The practical starting point is the existing Android phone. Agent Stage, iPhone comparisons, and wearable interfaces remain part of the longer-term direction.

## Decisions recorded

| Topic | Decision | Boundary |
|---|---|---|
| Project section | Sammy-LZ4 | Mobile research within the broader LZ4 vision |
| First device | Samsung Galaxy A16, nicknamed Sammy | Exact model variant and installed software versions not yet inspected |
| Mobile connectivity | Use the existing Spectrum connection for field tests | Actual voice and network-transition behavior still requires testing |
| Development | Use LENNY as the proposed development workstation | Android Studio and deployment setup not yet verified |
| Initial controls | Start Conversation and Stop; explicit user initiation | Voice-command handoff is a later implementation step |
| Initial AI connection | Evaluate an OpenAI-powered voice prototype | API configuration, credits, cost controls, and model choice pending |
| Continuity | Save selected context in the application's own session system | ChatGPT account memory and this chat do not transfer automatically |
| Later automation | Allow opt-in automatic handoff to approved owned devices | Standing permission is revocable; destination readiness must be checked |
| Device comparison | Start on Android and compare with iPhone and other devices later | No claim of cross-platform compatibility or test success yet |
| Glasses | Keep Meta, Google/Gemini-related, and possible custom LZ4 hardware as research directions | No product purchased, selected, or validated for this project |

## Proposed system

```mermaid
flowchart TD
    D["LENNY development"] -. "Build and install" .-> S["Sammy Android app"]
    S --> B["Authenticated LZ4 service"]
    H["Home Agent Stage"] -. "Future handoff" .-> B
    W["Compatible glasses"] -. "Future audio" .-> S
    B <--> M["Private saved context"]
    B <--> V["OpenAI voice processing"]
```

**Diagram status: proposed design, not a deployed system.**

The phone would handle the user interface, microphone, and playback. A supporting service would protect API credentials and manage authorized access and saved context. The service's hosting location and remote-access method remain to be chosen; selecting LENNY for development does not establish it as the production host.

A connection change may interrupt audio or require a new provider session. The application must restore its saved discussion state and clearly identify any gap. The design cannot assume that speech not received or saved before a disconnect is recoverable.

## First implementation path

1. Record Sammy's Android and One UI versions and exact model variant.
2. Verify the Android development tools on LENNY and the USB deployment connection.
3. Configure project API access and an agreed testing budget; verify any available credits.
4. Build and install a minimal voice app with explicit Start and Stop controls.
5. Implement private conversation checkpoints and controlled session recovery.
6. Run the baseline and mobile tests below before adding device handoff.

A native Android app is the proposed test vehicle. Background microphone use requires the appropriate Android permissions and service lifecycle. Screen-lock behavior is an acceptance test, not an assumed feature.

## Acceptance tests to run

| Test | Method | Evidence to record | Status |
|---|---|---|---|
| Start and stop | Start deliberately, speak, receive a reply, then stop | Permission behavior, audio result, and confirmation that capture ends | Not run |
| Conversation recall | Establish a harmless test fact and ask about it later | Correct recall within the test conversation | Not run |
| Screen lock | Lock Sammy during an active test session | Whether audio continues, interruptions, and notification behavior | Not run |
| Wi-Fi to cellular | Move an active test from home Wi-Fi to Spectrum data | Interruption duration, reconnection result, and retained context | Not run |
| Connection loss | Disconnect briefly and restore connectivity | Clear offline indication, recovery behavior, and any lost or repeated content | Not run |
| App restart | Stop the app, reopen it, and resume an authorized checkpoint | Context recovered after process termination, not just a live connection | Not run |
| Resource use | Run a timed session under recorded conditions | Battery change, mobile data use, and API usage or cost | Not run |
| Device comparison | Repeat the same scenario on a later iPhone or desktop client | Comparable results and platform limitations | Deferred |
| Explicit handoff | Request transfer to a ready, approved destination | Correct context, destination confirmation, and one active audio output | Deferred |

Use harmless test content. Screenshots and logs should show the result without exposing private conversations or credentials. No execution screenshots are available for this checkpoint; the diagram documents the intended design.

## Handoff requirements

The first transfer mode is command-controlled. Later, the owner may enable automatic handoff under an existing permission for particular devices; approval should not be requested again for every transition already covered by that setting.

A transition should positively identify the destination, confirm that it is ready, and coordinate microphone and speaker activity. Bluetooth signal loss by itself does not establish that the owner left home or that another device can continue the session.

## Open questions

- What Android version, One UI version, and exact A16 variant are installed?
- What development tools are already present on LENNY?
- Where will the supporting service and private checkpoints run?
- Which voice API configuration provides acceptable latency and cost?
- How much conversation history should be retained, and what are the deletion controls?
- Which wearable hardware exposes the required features with the chosen phone and app?

The current next step is Sammy's software inventory through **Settings → About phone → Software information**. Record the versions; omit IMEI, serial number, phone number, and account information from public documentation.

## Technical references

Official documentation reviewed during the December 10 planning session supports the proposed building blocks. It does not constitute an end-to-end test of Sammy-LZ4.

- [OpenAI Voice Agents Quickstart](https://openai.github.io/openai-agents-js/guides/voice-agents/quickstart/) — starting point for an interactive voice prototype.
- [OpenAI WebRTC voice connections](https://developers.openai.com/api/docs/guides/voice-webrtc) — voice transport and trusted-server handling of project credentials.
- [OpenAI API and ChatGPT billing](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform) — separate API billing and account configuration.
- [Run Android apps on a hardware device](https://developer.android.com/studio/run/device/) — development deployment to a physical phone.
- [Android foreground service types](https://developer.android.com/develop/background-work/services/fgs/service-types) — microphone-service requirements and restrictions.
- [Samsung Android version lookup](https://www.samsung.com/ae/support/mobile-devices/how-can-i-check-what-version-of-android-i-have-on-my-device/) — device software inventory.
- [Meta Wearables developer FAQ](https://developers.meta.com/wearables/faq/) — mobile developer toolkit and simulated-device testing; capabilities vary by hardware.
- [Android XR hardware access](https://developer.android.com/develop/xr/jetpack-xr-sdk/access-hardware-projected-context) — potential future wearable integration; compatibility with Sammy is not established.

[Sammy-LZ4 overview](../README.md) · [All reports](README.md)
