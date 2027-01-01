# Plaud NotePin S — Remote Trigger Research

**Can a Plaud NotePin S be triggered remotely?**

Not by the cloud. Not by an API. Not by a Shortcut, a Routine, a Zap, or a webhook.

That is the short answer. This repository is the long, sourced answer.

## The question

Can a NotePin S recording be started or stopped — or a file transfer / cloud sync triggered — by anything other than physically pressing the device or manually tapping in the Plaud phone app?

The question matters if you want to automate your own wearable recorder: start it from a schedule, a voice assistant, another app, or a computer across the room — or across the internet.

## The verdict

**No supported or automatable path can start or stop a NotePin S recording remotely.**

- There is **no public Plaud API** for device control. The sanctioned consumer tools (Plaud MCP and Plaud CLI) are read-only over files already in Plaud Cloud.
- Plaud's **Embedded SDK** — a closed, partner-only platform — deliberately does not expose record control. In Plaud's own guidance: *"Recording is device-driven. There are no start/stop-record methods."* Recording arrives in the SDK only as events.
- **Routines, Zapier, and webhooks** all operate downstream, on files already uploaded and transcribed. Zapier's Plaud integration has exactly one trigger and zero actions.
- The NotePin S has **no cellular radio** and no persistent network presence, so nothing on the internet can reach it directly. Every real-time control path is Bluetooth LE through a nearby phone or computer.

**One nuance, and it is the interesting part:** at the raw BLE protocol level, the firmware family *does* accept record start / pause / resume / stop commands — the phone app uses them, and a community project has proven them working on a Plaud Note Pro. **No public project has demonstrated them on a NotePin S.** Every NotePin S client published so far implements sync only. That makes NotePin S record control over BLE a plausible-but-unverified research direction, not an existing capability.

**Sync is different from record control.** Two non-tap triggers do exist:

1. Opening / connecting the Plaud app (or a community desktop client) auto-transfers files over BLE.
2. **Upload while charging:** pre-configure a saved 2.4 GHz Wi-Fi network in the app, and the device — when charging and idle — joins it and uploads directly to Plaud Cloud with no phone involved. It is device-initiated and condition-triggered; nothing external can summon it on demand.

## What was tried — six angles

The full report works through each angle separately, separating official documentation, working community implementations, and speculation:

1. **Developer API / SDK** — consumer access, the closed Embedded platform, its authentication and binding model, and why its recording surface is events-only.
2. **Bluetooth protocol** — the reverse-engineered GATT layout, encrypted bootstrap, record / file / Wi-Fi command families, and a project-by-project table of what is actually working, on which device.
3. **Phone-app automation surfaces** — Siri Shortcuts / App Intents, widgets, URL schemes, Android intents and Tasker, plus the documented difference between Note Pro and NotePin S on controlling a button-started recording from the app.
4. **Plaud Routines** — what a Routine's triggers and actions can and cannot touch.
5. **Integrations** — Zapier, IFTTT, webhooks, and community bridges: all one-way, all cloud-file-side.
6. **Hard limits** — connectivity, the two episodic Wi-Fi modes, and the absence of any documented cloud-to-device channel.

Plus a **Could not verify** section listing the six open questions that web sources alone cannot settle — starting with whether BLE record commands work on NotePin S hardware, and whether the app can stop a button-started NotePin S recording.

## Read the full report

➡️ **[REPORT.md](REPORT.md)** — complete findings, per-fact sources, the community project table, and the open questions.

## Related work

This research extends an earlier deep-dive into the NotePin's Bluetooth stack:

- **[plaud-notepin-ble](https://github.com/nbeitelman1/plaud-notepin-ble)** — the sibling project on the Plaud NotePin BLE protocol.

Where that project asks *how does the device talk over Bluetooth?*, this one asks *can anything other than a finger or a tap make it record?* — and answers it across the API, the app, the automations, and the protocol, not just over BLE.

## Scope and method

- Sources: official Plaud documentation and support articles, Plaud's public SDK repositories, and public community reverse-engineering projects — all cited in the report.
- Method: documentation and source research only; no device was tested live for this write-up.
- This is an architecture and findings summary. It contains no account credentials, no device serial numbers, and no non-public access material.

## License

MIT — see [LICENSE](LICENSE).
