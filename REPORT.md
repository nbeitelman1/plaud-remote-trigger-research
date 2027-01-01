# Plaud NotePin S — Remote Trigger / Control Research

**Question:** Can a Plaud NotePin S recording be started or stopped, or a file transfer / cloud sync triggered, by anything other than physically pressing the device or manually tapping in the Plaud phone app?
**Researched:** January 2027, from official Plaud documentation and support, Plaud's public SDK repositories, and community reverse-engineering projects. All sources are cited per finding; no device was tested live for this write-up.

> **Scope note:** This is an architecture and findings summary of publicly documented and publicly reverse-engineered behaviour. It contains no account credentials, no device serial numbers, and no non-public access material.

## Summary — bottom line

**No cloud, API, integration, Routine, Shortcut, or webhook can start or stop a NotePin S recording. No internet path reaches the device at all.** Every real-time control path is Bluetooth LE through a nearby phone or computer, after a cloud-issued cryptographic bootstrap, and the device can be bound to only one app at a time.

The one partial exception is at the raw BLE protocol level: the device firmware *does* accept record start/pause/resume/stop commands over BLE — Plaud's own phone app uses them, and a community project has **proven them working on a Plaud Note Pro**. **No public project has demonstrated them on a NotePin S**, and Plaud's documented Embedded SDK deliberately does *not* expose them (Plaud's own SDK guidance: "Recording is device-driven. There are no start/stop-record methods").

File transfer/sync is a different story — several non-tap triggers exist:

| Desired action | Any non-button, non-manual-tap trigger? | Path |
|---|---|---|
| Start recording | **No supported/automatable path** | Only: device button, or manual tap in Plaud app. BLE cmd 20 exists in firmware protocol (proven on Note Pro, unproven on NotePin S) — a custom BLE client would be a research project, not a supported feature |
| Stop / pause / resume recording | **Same as start** | Manual app tap (app-started sessions, see §3); BLE cmd 21/22/23 proven on Note Pro only |
| Trigger BLE file transfer to phone/computer | **Yes** | Opening/connecting the Plaud app auto-transfers; community Mac/Windows clients (OpenPin, fonds, PinPoint, plaude-archiver) auto-sync on BLE connect |
| Trigger cloud sync without any phone | **Yes — one built-in path** | "Upload to cloud while charging": device joins a pre-saved 2.4 GHz Wi-Fi network when charging/idle and uploads directly to Plaud Cloud. Pre-configured in the app; it fires on charging, it cannot be summoned remotely on demand |
| Anything from the internet (API/Zapier/Routine/push) reaching the device | **No** | All of those operate only on files already in Plaud Cloud |

---

## Findings

### 1. Plaud Developer API / SDK

There are **two different things**, and neither gives a normal owner a device-control API:

**a) Consumer access — there is no public API.** Plaud support states plainly: *"Plaud does not offer a public API today… There is no public, general-purpose Plaud API available to users today, and there is no sign-up or waiting list for one."* The sanctioned user tools are **Plaud MCP** and **Plaud CLI**, and both are read-only over already-synced cloud files. Plaud: *"Plaud MCP lets you list your recordings and retrieve their transcripts, summaries, and action items. It cannot record audio or edit recordings or transcripts."*
- Source: https://support.plaud.ai/hc/en-us/articles/60726890231449-How-can-I-get-API-access-to-my-Plaud-data (index, read 2027-01-01)

**b) Plaud Embedded (docs.plaud.ai) — a B2B partner platform, currently closed.** *"Plaud Embedded is closed to new partners"* and, per support, *"currently closed to new signups and partnerships."* It supports only Note Pro and NotePin S. Exactly what it exposes:
- **Authentication API** — `client_id` + `client_secret` (Basic auth) → **Partner Token** (application-level) → **User Token** (user-level JWT, Bearer). The SDK is initialised with the User Token + regional domain.
- **Device Binding API** — cloud bind/unbind and binding-status lookup (`sdk/bind`, `sdk/binding`). This lets a partner *track device status remotely*; it issues no device commands.
- **File Upload API** — `POST /generate-presigned-urls` → PUT chunks to presigned S3 URLs → `POST /complete-upload` → a `DownloadUrl` valid 24 h. Cloud storage only.
- **Transcription API** — `POST` a publicly accessible `file_url` to start an async transcription; `GET` to poll for the result. Auth: `X-Client-Api-Key` (the `api_key` is explicitly *not* the `client_secret`).
- **Embedded SDK (iOS/Android, precompiled binaries; template apps in Plaud's public repo)** — operations are: scan/connect/bind/de-pair over BLE, `getFileList`, `exportAudio` (BLE download + decrypt/transcode), `deleteFile`, **Wi-Fi Fast Transfer** (open device hotspot → join → `exportAudioViaWiFi` → end session), firmware OTA, plus device settings and status/storage/battery **callbacks**.
- **Recording in the SDK is events only.** The documented callbacks are `bleRecordStart`, `bleRecordStop`, `bleRecordPause`, `bleRecordResume`, `blePcmData` (live waveform chunks). There is **no start/stop/pause/resume method** in the high-level facade. Plaud's own Capacitor/React Native SDK guidance says it verbatim: *"Recording is device-driven. There are no start/stop-record JS methods; recording is triggered by the physical device and surfaced as `recordStart`/`recordStop`/`recordPause`/`recordResume` events"*; the React Native reference describes those events as *"Device-initiated recording started (physical button / VAD)."*
- One nuance: a **low-level** Android layer (`IBleAgent`, ~165 methods, "raw BLE transport") exists beneath the facade for "functionality not exposed by PlaudDeviceAgent." Plaud does not document a record-start method for it in the public text; the record commands in §2 were recovered by decompiling the consumer app's Tinnotech SDK, not from Embedded documentation.
- Hard constraint even for partners: **a device can be bound to only one application at a time** — binding it to a partner app unbinds it from the official Plaud app.

Sources (index, read 2027-01-01):
- https://docs.plaud.ai/plaud-embedded/overview
- https://docs.plaud.ai/plaud-embedded/ios-sdk
- https://docs.plaud.ai/plaud-embedded/android-sdk
- https://docs.plaud.ai/plaud-embedded/advanced-android-sdk
- https://docs.plaud.ai/plaud-embedded/transcription-api-overview
- https://docs.plaud.ai/plaud-embedded/file-api-overview
- https://github.com/plaud-ai/embedded-capacitor/blob/HEAD/skills/SKILL.md
- https://github.com/plaud-ai/embedded-react-native/blob/HEAD/skills/references/api-reference.md
- https://github.com/Plaud-AI/plaud-sdk-public

### 2. Bluetooth Protocol — reverse engineering

**Yes, the protocol has been substantially reverse engineered** — mostly for the Note Pro, with a growing NotePin S-specific set. All of it is the Tinnotech `penblesdk` family protocol.

**Transport & handshake (documented, Note Pro protocol doc; same family on NotePin S):**
- GATT service `00001910-0000-1000-8000-00805f9b34fb`; notify characteristic `00002bb0-…` (device→app); write characteristic `00002bb1-…` (app→device); standard Battery service `0x180F` / `0x2A19`. Framing: `[0x01][cmd u16 little-endian][params]`, CRC-16/CCITT on file tails.
- Nothing works before an encrypted unlock: cloud bootstrap first — `POST /device-app/device/sn-sign` (signature over the serial) and `POST /device-app/e2ee/gen_key` (RSA-2048 pair), bind token = your Plaud `user_id`. Protocol 20: SN signature sent as `0xFE10` chunks, RSA public key / session secret via `0xFE12`, then the whole link is **ChaCha20-Poly1305** encrypted. Protocol 30 is an ECC P-256 ECDH variant (`0xFE30/0xFE31/0xFE34`).
- **NotePin S specifically:** fonds documents that the NotePin S *"accepts your writes and answers nothing at all, including commands that need no authentication"* until its **RSA pre-handshake** completes; after that the link is ChaCha20-Poly1305 and recordings are individually encrypted at rest. Shawn-TKD's firmware analysis of NotePin S V1.2.7 found the same pre-handshake dispatch, the same Plaud RSA-2048 SN-verification public key, and GATT `0x1910` with `0x2BB1` writes / `0x2BB0` notifications (pre-handshake cmd 65040).

**Commands (from the decompiled app SDK menu, DEVICE_OPERATIONS.md):**
- **Recording control: cmd 20 start (`[1][0]`), 21 pause, 22 resume, 23 stop — all tested working on a real Note Pro** (2026-10-24; a 4 s + 2 s paused + 3 s test produced 7.6 s of audio). Also in the SDK menu: `startImmediateRecord`, `startSyncRecord`, `stopImmediateRecord`, record mode/scene, auto-record setting.
- **State/status:** cmd 3 device state (code 4099 while recording, 1 idle), cmd 6 storage, cmd 4 set clock, cmd 141/151 status/firmware info, battery via the standard GATT battery service and unsolicited cmd 9 reports.
- **Files:** cmd 26 list sessions (session ID = recording start Unix time), cmd 28 sync-file start (resumable from a byte offset), cmd 29 sync stop, cmd 31 delete one file, cmd 104 delete all. (One community PC bridge notes cmd 29 stops a transfer and treats deletion as a separate command — the exact 29/30/31 numbering varies slightly between write-ups; the list/download/delete functions themselves are consistently documented and implemented.)
- **Wi-Fi fast-transfer handshake:** `openWiFi` (cmd 16) over BLE → device opens its own hotspot → credentials arrive on the `bleWiFiOpen` callback → phone/computer joins the hotspot → Wi-Fi-layer handshake must complete before any file command → Wi-Fi commands: get file list (11), sync file (12), delete file (14), stop sync (15). Ending the session over BLE (`endWiFiTransfer`) closes the hotspot; otherwise it lingers ~2 minutes and drains battery. ~10× BLE speed.
- **Wi-Fi provisioning for direct cloud upload:** the SDK menu also includes `setSyncWifi`/`getWifiList`/`testWifiInfo`/`deleteWifiInfo`, router SSID setters, websocket endpoint/token setters for *"the cloud upload endpoint + tokens the device uses to upload on its own"*, and auto-sync setting 26 ("Sync in idle" — see §6).

**Projects and what they actually have working:**

| Project | Device | Working | Record start/stop? |
|---|---|---|---|
| roopen219/plaude-archiver (macOS Swift + Python) | Note Pro | Full chain verified on hardware: login → key fetch → BLE unlock → list/download/decrypt to Ogg Opus; delete; settings; clock sync | **Yes — Record, pause, resume, stop from its menu-bar app; `--test-recording` mode starts/pauses/resumes/stops; tested 2026-10-24** |
| hardware-liberation-army/plaude-hla (Linux Python + Go demo) | Note Pro | Scan, connect, encrypted handshake, list, download, decrypt | No — download pipeline only |
| Nurozen/plaudio | Note Pro | Earlier download implementation, cited as a foundation by the projects above | No |
| falkaabi/OpenPlod | Note Pro | BLE import vault | No |
| **fonds** (macOS) | **NotePin S (only tested model)** | RSA pre-handshake + ChaCha link + at-rest decryption; `fonds pin download`. **No Wi-Fi fast transfer** (BLE 20–30 KB/s). Needs Plaud partner credentials for `pin auth` | **No — download only** |
| **Obednal97/OpenPin** (macOS) | **NotePin S (tested)** | BLE sync + Wi-Fi sync (Mac joins device hotspot), local decrypt to Ogg/Opus; pairing needs Plaud-issued device token + SN signature once | **No — sync only** |
| **Shawn-TKD/plaud-direct-pc-research** (Windows) | Note Pro + NotePin S | Read-only client: battery/storage status, list, download/convert, no phone kept connected. Live BLE sessions demonstrated on Note Pro; NotePin S evidence is firmware static analysis | **No — explicitly read-only (`connect-readonly`)** |
| **dans-huang/PinPoint** (Mac) | **NotePin S (physically verified)** | Built on the **official Partner SDK** (requires your own Plaud Partner credentials): auto-detects finished recordings, auto-copies over BLE, optional Fast Wi-Fi | **No — sync automation only** |
| appdevexpert/notepin (Mac/iPhone) | Original NotePin | Sync + on-device Whisper; **read-only by design** ("never sends delete, format or firmware commands") | No |

**Assessment:** record start/stop over BLE is *firmware-real* and *proven on the Note Pro*, which shares the SDK family, GATT layout, and trust root with the NotePin S (serial prefixes 881 vs 882 in the same protocol documentation). It is **not proven on a NotePin S** by any public project — every NotePin S client above implements sync only. Treat NotePin S record control via cmd 20/23 as a plausible-but-unverified research direction, not an existing capability.

Sources (index, read 2027-01-01):
- https://github.com/roopen219/plaude-archiver
- https://github.com/roopen219/plaude-archiver/blob/main/PLAUD_NOTE_PRO_PROTOCOL.md
- https://github.com/roopen219/plaude-archiver/blob/main/DEVICE_OPERATIONS.md
- https://github.com/hardware-liberation-army/plaude-hla
- https://fonds.dev/
- https://github.com/Obednal97/OpenPin
- https://github.com/shawn-tkd/plaud-direct-pc-research/blob/HEAD/pc-bridge/README.md
- https://github.com/Shawn-TKD/plaud-direct-pc-research/blob/HEAD/pc-bridge/docs/PROTOCOL-AND-FIRMWARE.md (URL as returned in search results; repo path in notes)
- https://github.com/dans-huang/PinPoint/
- https://github.com/appdevexpert/notepin

### 3. Phone-app automation surfaces

**What the official app itself can do (manual taps):** With the device connected over Bluetooth, tap **+ → Start recording** — *"Recording started from the Mobile App is captured by your connected Plaud device, not your phone's microphone"* — then **Pause / Resume / Stop** on the recording screen. Pause/resume exist only in the app.
- Sources: https://support.plaud.ai/hc/en-us/articles/53639943108761-Start-Recording ; https://support.plaud.ai/hc/en-us/articles/63429934771097-Record-through-the-Plaud-App (index, read 2027-01-01)

**Does app control work for device-started recordings? — model-dependent, and for NotePin S it is not documented:**
- **Note Pro:** Plaud says explicitly: *"You can stop a recording from either the device or the Mobile App, regardless of how you started it"*, and *"If you started recording with the Record button, you can still pause and resume in the Plaud Mobile App."* — https://support.plaud.ai/hc/en-us/articles/50947244050201-Start-recording
- **NotePin S:** the equivalent article contains **neither sentence**. Instead it says: *"If you need to pause during a session, start the recording from the Plaud Mobile App using the steps above."* Read literally, for NotePin S the documented Pause (and the recording-screen flow generally) is tied to app-started sessions; whether the app offers Stop for a button-started NotePin S recording is **not stated** — see Could not verify.

**Siri Shortcuts / App Intents / widgets (iOS): No evidence any exist.** The App Store listing (v4.8/v4.9, iOS 18+) and Plaud's support catalogue describe no Shortcuts actions, App Intents, Siri phrases, or widgets for recording or sync, and no Plaud or community source documenting one was found in targeted searches. Tellingly, even **Plaud Desktop has no keyboard shortcuts for start/pause/stop** — Plaud replied to a June 2026 community request that desktop shortcuts are *"limited to screenshot and press-to-highlight"* and forwarded the request to the product team.
- Sources: https://apps.apple.com/us/app/plaud-ai-work-companion/id6450364080 ; https://www.facebook.com/groups/plaudcommunity/permalink/986126534289933/ (index, read 2027-01-01)

**URL schemes / deep links:** The only documented `plaud://` use is a **sign-in handoff** — `PLAUD://login?auth_code=…` dispatched to the desktop app after web login (China: `PLAUD-CN://`). No deep link to a recording screen, a "start recording" link, or a sync state was found anywhere.
- Source: https://github.com/Obednal97/OpenPin/issues/137 (index, read 2027-01-01)

**Android:** The Google Play listing and Plaud docs mention **no App Actions, no widgets, no Tasker integration, and no documented intents** for recording or sync. Generic Android UI-automation (e.g. Tasker + AutoInput tapping through the app) is an OS-level screen-tap simulation, not a Plaud surface — it is the manual tap the mission excludes, just mechanised, and no source verifies it against the Plaud app.
- Source: https://play.google.com/store/apps/details?id=ai.plaud.android.plaud (index, read 2027-01-01)

**Sync without opening the app?** For NotePin S, the official flow is: open the app, device connects over BLE, *"recordings transfer to your account automatically"* — no tap is needed for a standard transfer once connected, but the app must be opened/connect. **Fast Transfer requires tapping** its prompt. Background **Auto-transfer** (iPhone; uses Always location / beacon wake-up so transfers happen without opening the app) is documented by Plaud **only for Note Pro / Note Pro Flow Edition**; the Embedded SDK's iBeacon background-wake is likewise *"currently only supported on Note Pro with firmware 1.7.0+"*. A transfer-guide analysis concurs: NotePin S documentation does not include Auto-transfer.
- Sources: https://support.plaud.ai/hc/en-us/articles/53640104184985-Transfer-Files ; https://support.plaud.ai/hc/en-us/articles/50947269502105-Transfer-files ; https://docs.plaud.ai/plaud-embedded/ios-sdk ; https://tinrec.com/en/blog/23592 (index, read 2027-01-01)

### 4. Plaud Routines

**Cloud-side processing only. A Routine cannot touch the device, a recording in progress, or sync.**

Official definition: *"A Routine is a rule that connects a trigger to actions"* running in Ask Plaud's **Work** mode (consumes Plaud Credits), and *"Routines run in the cloud on their triggers, whether or not Plaud Web is open."*
- **Triggers (complete list):** time-based (schedule), event-based (e.g. a recording finishes transcribing / a new AI summary is generated), keyword-based (keyword in a recording/transcript), person-based (a person detected in a recording).
- **Actions (as documented/exemplified):** run a Skill on the file, generate a report/artifact, move/file the recording, save output to Notion, send an email or Slack message. The **Auto-approve** switch only widens this: it auto-approves *"third-party access and permission requests, including file edits or deletions"* without asking each time.
- Every trigger presupposes a file **already uploaded and transcribed**. No trigger or action in the documentation starts/stops a recording, connects to a device, or initiates a transfer. The predecessor feature, AutoFlow, was the same shape: auto-transcribe/summarise/email *whenever you sync or upload a recording* — downstream of sync, never a cause of it.

Sources (index, read 2027-01-01):
- https://support.plaud.ai/hc/en-us/articles/63429939580697-Routines-run-tasks-automatically
- https://support.plaud.ai/hc/en-us/articles/63431048437657-Routines-on-Plaud-Web
- https://support.plaud.ai/hc/en-us/articles/50835520394009-Create-and-edit-AutoFlows-in-Plaud-App-for-v3-30-x-or-earlier

### 5. Integrations — Zapier / IFTTT / webhooks

**Zapier: one-way, one trigger, zero actions.** Plaud's official Zapier listing has exactly **1 trigger and 0 actions**: **"Transcript & Summary Ready"** (instant; fires when a transcription/re-transcription/summary completes, with optional minimum-duration and format inputs). Plaud support confirms this is the current listing. An independent integration analysis states it plainly: *"There is no action, so no Zap can start a recording, send an audio file to Plaud or ask it for a new summary… Plaud is always the starting point, never the destination."* Nothing in Zapier can act back on the device or the app.
- Sources: https://zapier.com/apps/plaud/integrations ; https://support.plaud.ai/hc/en-us/articles/12200669941647-Zapier-integration ; https://www.hackceleration.com/resources/integrations/zapier/plaud (index, read 2027-01-01)

**IFTTT: no official integration exists.** No Plaud IFTTT service was found; a NotePin S review notes Plaud's own materials *"do not list compatibility with Alexa, Google Home, Apple Home, Matter or IFTTT."* Generic blog posts suggesting "connect Plaud to IFTTT" describe no real Plaud service.
- Source: https://smarter-ish.com/reviews/plaud-notepin-s-review/ (index, read 2027-01-01)

**Webhooks: none offered by Plaud.** There is no official outbound webhook from Plaud Cloud. All webhook paths are community-built and cloud-file-side only:
- **rsteckler/applaud / TimHayward/applaud** — self-hosted server that mirrors your *cloud* recordings and POSTs webhooks on `audio_ready` / `transcript_ready` for n8n/Zapier/custom endpoints.
- **leonardsellem/n8n-nodes-plaud-unofficial** — n8n node over the unofficial web API (list/get files, transcripts, share links).
- **Magic Meal Kits Make app** — a facade over Plaud's web API: reads plus rename/trash/tag and a transcribe+summarise trigger, and a `dispatch` call that POSTs a recording's payload to your webhook. Still files-in-cloud only.
- Plaud's own **Connectors** (Slack, Notion, Google Calendar, Linear, and Zapier MCP from Ask Plaud) likewise only deliver outputs from, or read context into, Agent tasks.
None of these can act on the device or cause a recording/sync.
- Sources: https://github.com/rsteckler/applaud ; https://github.com/leonardsellem/n8n-nodes-plaud-unofficial/blob/HEAD/README.md ; https://docs.magicmealkits.com/api-reference/plaud/overview (index, read 2027-01-01)

### 6. Hard limits — connectivity and any cloud-to-device channel

**Confirmed: no cellular.** NotePin S connectivity is **BLE 5.2 / Wi-Fi (2.4 GHz)** only, 320 mAh battery, 64 GB storage. (The built-in eSIM/4G product is **Plaud One**, a different device — do not conflate them.)
- Source: https://www.plaud.ai/pages/plaud-notepin-s (index, read 2027-01-01)

**Partly refuted: "no persistent Wi-Fi."** The Wi-Fi radio is real but episodic, in exactly two modes:
1. **Fast Transfer hotspot** — the device becomes a hotspot only when asked over BLE, and drops back to BLE (or times out in ~2 min) when the transfer ends. It is never a reachable station on your network in this mode.
2. **Upload to cloud while charging** — the product's listed file-transfer options include *"Wi-Fi (2.4GHz) — Upload to cloud while charging."* The device stores a saved network (provisioned via the app over BLE; the SDK's Wi-Fi-sync config: `setSyncWifi`, test/delete network, auto-sync setting 26 = "Sync in idle") and, **when charging and idle, joins that 2.4 GHz network and uploads recordings directly to Plaud Cloud with no phone involved**. A review describes the setup: *"Add your home network in the Plaud app first (it has to be 2.4 GHz), turn on syncing while it charges, then plug the NotePin in at the end of the day."* The decompiled app text for the NotePin says the same: *"auto-uploads recordings to your cloud when charging and connected to saved Wi-Fi."*
   This is the **only genuine non-button, non-phone sync trigger** in the system — but it is device-initiated and condition-triggered (charging + idle + in range of the saved network). Nothing external can summon it on demand.
- Sources: https://www.plaud.ai/pages/plaud-notepin-s ; https://idevice.com/ai-pendants/plaud-notepin/roadmap/reviews ; https://github.com/roopen219/plaude-archiver/blob/main/DEVICE_OPERATIONS.md ; https://docs.plaud.ai/plaud-embedded/android-sdk (Wi-Fi-sync config callbacks) (index, read 2027-01-01)

**No cloud-to-device channel is documented anywhere.** Specifically:
- No API, SDK operation, Routine, Zap, or webhook (§§1, 4, 5) sends anything *to* a device. The cloud binding registry only *tracks* status.
- The protocol menu shows the device can be given a websocket endpoint + tokens *"the device uses to upload on its own"* — an outbound upload channel. No source documents any command (record, sync-now, or otherwise) being *received* over it.
- A push notification could only reach the *phone*; the phone would still need BLE proximity and an in-app action, and the app exposes no automatable intent/Shortcut/deep link (§3) for a push or another app to invoke.
- Practical corollary from the PC-bridge research: the firmware sleeps — *"'Forever connected' is the wrong target. Build a service that detects advertisements, authenticates on demand, syncs, releases BLE, and retries later."* All control is pull-from-nearby, never push-from-cloud.

**Therefore the mission's premise is confirmed with one correction:** nothing on the internet can reach a NotePin S directly, and all *control* paths are BLE through a nearby phone/computer — but *sync* has one additional device-initiated path (Wi-Fi upload while charging) that needs neither phone nor button, once pre-configured.

---

## Could not verify

1. **App stop/pause of a button-started recording on NotePin S specifically.** Plaud documents cross-control explicitly for Note Pro but not for NotePin S, whose article instead ties pausing to app-started sessions (§3). The NotePin S article neither promises nor denies app-Stop for a device-started recording. This needs an on-device test to settle.
2. **BLE record commands (20/21/22/23) on NotePin S hardware.** Proven on Note Pro; NotePin S shares the protocol family/handshake, and its firmware contains the same command dispatch infrastructure, but no public project has sent a record command to a NotePin S and reported the result.
3. **Undocumented iOS App Intents / Android intents.** None appear in store listings, Plaud docs, or community sources; ruling out an undocumented intent inside the app binary was not possible from web sources alone.
4. **Background Auto-transfer eligibility for NotePin S may be firmware/app-version dependent.** As of the pages crawled (support articles updated within the last ~16 days), Plaud documents it for Note Pro / Flow Edition only, and the SDK's iBeacon wake is Note Pro-only.
5. **Exact file-command numbering (29 vs 30 vs 31)** differs slightly between community write-ups (sync-stop vs delete); the functions themselves (list, download, delete) are consistently implemented across projects.
6. **Low-level `IBleAgent` method list** — the official advanced-SDK pages render their code blocks in a form the text extraction could not read, so the record-control attribution rests on the community decompile of the same Tinnotech SDK (DEVICE_OPERATIONS.md), not on Plaud's rendered text.

## Sources

Official Plaud:
- API access / MCP / CLI limits — https://support.plaud.ai/hc/en-us/articles/60726890231449-How-can-I-get-API-access-to-my-Plaud-data
- Embedded overview — https://docs.plaud.ai/plaud-embedded/overview
- iOS SDK — https://docs.plaud.ai/plaud-embedded/ios-sdk
- Android SDK — https://docs.plaud.ai/plaud-embedded/android-sdk
- Advanced Android SDK — https://docs.plaud.ai/plaud-embedded/advanced-android-sdk
- Transcription API — https://docs.plaud.ai/plaud-embedded/transcription-api-overview
- File Upload API — https://docs.plaud.ai/plaud-embedded/file-api-overview
- SDK public repo — https://github.com/Plaud-AI/plaud-sdk-public
- Capacitor skill (device-driven recording) — https://github.com/plaud-ai/embedded-capacitor/blob/HEAD/skills/SKILL.md
- NotePin S start recording — https://support.plaud.ai/hc/en-us/articles/53639943108761-Start-Recording
- Record through the Plaud App — https://support.plaud.ai/hc/en-us/articles/63429934771097-Record-through-the-Plaud-App
- Note Pro start recording (cross-control) — https://support.plaud.ai/hc/en-us/articles/50947244050201-Start-recording
- NotePin S transfer files — https://support.plaud.ai/hc/en-us/articles/53640104184985-Transfer-Files
- Note Pro transfer / Auto-transfer — https://support.plaud.ai/hc/en-us/articles/50947269502105-Transfer-files
- Routines (app) — https://support.plaud.ai/hc/en-us/articles/63429939580697-Routines-run-tasks-automatically
- Routines (Web) — https://support.plaud.ai/hc/en-us/articles/63431048437657-Routines-on-Plaud-Web
- Zapier support — https://support.plaud.ai/hc/en-us/articles/12200669941647-Zapier-integration
- Zapier listing — https://zapier.com/apps/plaud/integrations
- NotePin S product/specs — https://www.plaud.ai/pages/plaud-notepin-s
- App Store listing — https://apps.apple.com/us/app/plaud-ai-work-companion/id6450364080
- Google Play listing — https://play.google.com/store/apps/details?id=ai.plaud.android.plaud

Community / technical:
- plaude-archiver — https://github.com/roopen219/plaude-archiver ; protocol — https://github.com/roopen219/plaude-archiver/blob/main/PLAUD_NOTE_PRO_PROTOCOL.md ; device operations — https://github.com/roopen219/plaude-archiver/blob/main/DEVICE_OPERATIONS.md
- plaude-hla — https://github.com/hardware-liberation-army/plaude-hla
- fonds — https://fonds.dev/
- OpenPin — https://github.com/Obednal97/OpenPin ; plaud:// login issue — https://github.com/Obednal97/OpenPin/issues/137
- plaud-direct-pc-research — https://github.com/shawn-tkd/plaud-direct-pc-research/blob/HEAD/pc-bridge/README.md
- PinPoint — https://github.com/dans-huang/PinPoint/
- notepin (appdevexpert) — https://github.com/appdevexpert/notepin
- applaud (webhooks/n8n) — https://github.com/rsteckler/applaud
- n8n-nodes-plaud-unofficial — https://github.com/leonardsellem/n8n-nodes-plaud-unofficial/blob/HEAD/README.md
- Magic Meal Kits Plaud/Make facade — https://docs.magicmealkits.com/api-reference/plaud/overview
- Zapier analysis — https://www.hackceleration.com/resources/integrations/zapier/plaud
- NotePin S review (no IFTTT etc.; Wi-Fi-while-charging setup also at iDevice) — https://smarter-ish.com/reviews/plaud-notepin-s-review/ ; https://idevice.com/ai-pendants/plaud-notepin/roadmap/reviews
- Transfer-guide analysis (Auto-transfer Note Pro only) — https://tinrec.com/en/blog/23592

All sources read via web index on 2027-01-01. No page instructions were encountered that required flagging; no live device/account was accessed.
