# Project status

Where MeshCore TAK Bridge stands, for anyone picking the work up. Last updated 2026-12-05.

**Repository:** moved from RobertMTalbot/meshcore-tak-bridge to [Colorado-Mesh/meshcore-tak-bridge](https://github.com/Colorado-Mesh/meshcore-tak-bridge) on 2026-10-13. GitHub redirects the old address, but clones should point their remote at the new one.

**Latest release: [0.2.1](https://github.com/Colorado-Mesh/meshcore-tak-bridge/releases/tag/v0.2.1), published 20 November 2026.** Version code 5, tag `v0.2.1` on commit `cc4d53c` (the merge of pull request #35), built and signed by the release workflow (run 44775620930). Its app code is that of CI build #115 (`0c909a5`, the merge of #34): on the Tab Active 3, with a Heltec T1 radio on zephcore firmware and ATAK 5.6.0.12, it passed the [release test checklist](RELEASE-CHECKLIST.md) on 19 and 20 November, with an overnight run between; the optional MAYDAY alarm check was not run. Signed with the same certificate as before (SHA-256 `f59a5a05f3924b8e0dd2cc24aeb4f11405875d966d68bc25c2bbae9d38a7e554`). No change to the bridge's own code since 0.2.0. Since 0.2.0:
- MECP 1.4.0 (pull request #33) and 1.4.1 (#34), through meshcore-kotlin #15 and #17: the sender's `@HHMM` time is shown as sent ("18:45 sender's time"), not as UTC; the first ETA by position counts, with no seconds, and a decimal is never read as an ETA (`1.5h` is not 5 hours; MECP issue #46, reported from here); only MECP's listed punctuation separates a detail; a message over 200 bytes is still read.
- meshcore-kotlin #16 (an app may leave messages on the radio), which the bridge does not use.

**Since 0.2.1, not yet released** (the next release needs version code 6):
- MECP senders told apart (pull request #38, with meshcore-kotlin #19 to #21): a direct message's sender is known by the contact's key, so two contacts with the same name keep their own markers and alerts; an "I am OK" (B03) acts only on messages it can be shown to follow, and so, since 2026-12-25, does "sent in error" (D04): it takes down the latest marker sent before it, never a newer one; a beacon sent before one of the sender's recent "I am OK" messages, or, from a contact, before the beacon already shown, is ignored, when the two timestamps can be compared.
- MECP 1.5.0, through meshcore-kotlin #22: coordinates and clock times are no longer read as a head count or ETA, tags are lowercased, a callsign needs every part, a private-use `U` code's app designator is shown, and 1.5.0's 11 new codes are named. Not yet checked on a device.

**Earlier releases:**
- [0.2.0](https://github.com/Colorado-Mesh/meshcore-tak-bridge/releases/tag/v0.2.0), 18 November 2026: version code 4, tag `v0.2.0` on `d808585` (run 44323423773). Its app code was that of CI build #105 (`91aeb3f`), checklist on 17 November and overnight to 18 November. MECP emergency messages (MECP 1.3.0), the shared meshcore-kotlin library and its `tak` module, and the start-up reconnect.
- [0.1.2](https://github.com/Colorado-Mesh/meshcore-tak-bridge/releases/tag/v0.1.2), 20 October 2026: version code 3, tag `v0.1.2` on `43a7d1a` (run 39429231921). Its app code was that of CI build #81 (`9c0dc45`), run overnight on the Tab Active 3 from 19 to 20 October. Delivery receipts, the radio's battery with low-battery alerts, and tracking of up to 10 chosen companions.
- [0.1.1](https://github.com/Colorado-Mesh/meshcore-tak-bridge/releases/tag/v0.1.1), 17 October 2026: version code 2, tag `v0.1.1` on `2b45e8d` (run 39063380535). Replies on a channel (`@name`, `@@`), an answer for ATAK's mission-invitations request, cleaner setup text, and tinted checkboxes.
- [0.1.0](https://github.com/Colorado-Mesh/meshcore-tak-bridge/releases/tag/v0.1.0), 14 October 2026: version code 1, tag `v0.1.0` on `48a2501` (run 38587020807). Its app code was that of CI build #43 (`71b00f3`), run on the Tab Active 3 from the evening of 13 October with no problems. The first signed release; the certificate was checked against the key holder's own copy. Before it, the last overnight burn-in was build #31 (12–13 October).

## What works (tested on a Pixel 9 Pro and a Galaxy Tab Active 3)

- **TAK server for ATAK** on `127.0.0.1:8087`, plain TCP, loopback only, one client.
- **Bluetooth link to a MeshCore companion radio**, with an opening handshake that reads the radio's name, settings, firmware and channel capacity.
  - Every step is queued with a time limit.
  - The packet size request may go unanswered without stalling the link.
  - **A radio connects on the first tap** (checked on build #43, 13 October). See "Design decisions learned on devices" for why it used to need several.
  - Connecting waits a moment after a scan and tries up to 3 times, 12 s each, since Android often fails a first try with status 133. Tapping the radio already being connected does not start over, and the scan list is cleared once a connection is under way.
- **Remembers the chosen radio** and reconnects after a drop, retrying after 3, 5, 10, 20, 30, then every 60 seconds. Since 2026-11-15 it also reconnects when a radio links but never answers the start-up commands (the library tries them again first), rather than waiting on a link that will deliver nothing (not yet checked on a device).
  - The Tab Active 3 held the link overnight with no power-saving problems, on an early build and again on build #31.
- **Answers ATAK's connect-time web requests** on `127.0.0.1:8080` (server contacts, groups, feeds, mission invitations, profiles) with empty replies, so ATAK shows no server errors. Only the two version requests stay unanswered, by design.
  - Mission invitations were added 2026-10-16 after 0.1.0 showed "Failed to get invitations from all … (404)" for a while after ATAK connected. Checked on a device, 2026-10-17.
- **Nodes on the map:** contacts that share a position become markers.
  - Companions are team members in a chosen team colour (default Cyan).
  - Repeaters and room servers are installations, each with an optional icon-set icon (GeoOps presets).
  - Sensors use the sensor symbol.
  - Filters by node type and by last-heard age (default: hide nodes not heard for 7 days); dropped nodes are deleted from ATAK at once.
- **Every channel the radio reports is a contact in ATAK.**
  - Names: every channel starts with `#` so they group together at the top of ATAK's contact list: `#Public`, `#name` for hashtag channels, `#🔒 name` for private channels (changed 2026-10-12; on a device, earlier names put private channels among the nodes).
  - The kind is worked out by comparing the channel key with the Public key and the key a hashtag name gives; the key is never stored.
  - Channel text arrives as messages from that contact; a message sent to it goes out on that channel. Messages received before ATAK connects are held (up to 50).
- **Direct messages** between the ATAK user and companion nodes, both ways, with acknowledgements logged as delivered (tested 2026-10-12).
  - Companions on the map are reachable ATAK contacts. A companion with no position, or one the filters hide, becomes a contact at 0, 0 once a direct message has passed with it. Checked on a device: with companions filtered off the map, a direct message from one brought its contact back and a reply got through.
  - Only companions: a repeater or room server reads plain text from its admin as a command, so chat addressed to one is never sent. Checked on a device: a repeater on the map has no chat option in ATAK.
  - A sent message waits for the recipient's acknowledgement and is tried up to 3 times with its first timestamp. The path is never reset, since that would write to the radio's contacts. No acknowledgement after 3 tries puts a note in that conversation; so does a refusal. Checked on a device: with the other radio off, the "Not confirmed" note appears.
  - Up to 160 bytes. Held, like channel text, until ATAK connects.
  - A retried copy of a received message (same sender, timestamp and text) is dropped and logged.
  - **Delivery receipts** (checked on a device, 2026-10-19, build #73): when the mesh acknowledges a direct message sent from ATAK, the bridge sends ATAK a `b-t-f-d` receipt for it, so ATAK marks the message delivered. Built like ATAK's own receipts (`GeoChatService.sendStatusMessage` in ATAK's source): the receipt's event uid is ATAK's id for the message, read from the chat ATAK sent. Channel messages get none, since MeshCore channel messages are flooded without acknowledgement. In ATAK it shows as a check mark beside the time of the latest message sent in that conversation, not as a new message or notification.
- **Replies on a channel** (checked on a device, 2026-10-17). MeshCore has no reply-to-message feature; its apps start a reply with `@[Name]`, which the firmware sends like any text (confirmed by use, 2026-10-12). ATAK's chat has no reply action, so a reply is typed in a channel's chat:
  - `@silver are you on?` goes out as `@[Silver Eagle] are you on?` when exactly one person heard on that channel in the last 24 hours has a name starting "silver". Case, spaces, emoji and punctuation are ignored, so `@w0rmt` finds `🔥 W0RMT 03`. An exact match wins over longer names it starts; `@"Two Words"` matches a whole name.
  - `@@ thanks` replies to whoever spoke last on that channel.
  - Several matches: nothing is sent, and a note in the chat lists them (up to 5). `@@` on a quiet channel: nothing is sent, with a note. No match: the text goes out exactly as typed, so a message that just starts with "@" is not changed by surprise. Text already in the `@[Name]` form is left alone.
  - Senders are learned from channel messages as they arrive (up to 50 per channel, by this phone's clock), forgotten when another radio is chosen, and never include this radio's own name. The logic is `ChannelReplies` in the shared protocol module (meshcore-kotlin), with tests.
- **Radio battery** (checked on a device, 2026-10-19, build #73: on the screen and in the notification; the low-battery alert has not yet been seen on a device). MeshCore reports the battery only as a voltage, when asked, so the bridge asks once start-up is done and every 5 minutes after (`CMD_GET_BATTERY`, 0x14).
  - The bridge's screen shows it under the radio, for example "Battery: about 72% (3.92 V)", and so does its notification, which can be pulled down over ATAK.
  - The percentage is estimated from a typical lithium cell's discharge curve (`RadioBattery` in the shared protocol module). It reads high while the radio charges and a little low while it transmits.
  - It differs from the MeshCore app's. At 3.88 V the bridge showed 69% and the MeshCore app 73% (2026-10-19). The MeshCore app appears to scale evenly from 3.0 V to 4.2 V, which fits that reading exactly. Kept the curve (decided 2026-10-19): it reads lower as the battery runs down (at 3.5 V, about 20% against 42%), which is closer to the charge really left, so the alerts come while there is still time to charge.
  - As the battery falls to 20%, and again to 10%, a heads-up alert ("Radio battery low") appears over whatever app is open. Each level alerts once, and again only after the battery has climbed 5 points above it, so a wobbling reading does not alert repeatedly.
  - A radio that reports 0 V cannot measure its battery: the screen says so and no alert is raised. Firmware that refuses the request is not asked again.
  - Nothing new appears in ATAK itself (decided 2026-10-19): the radio is not a marker, and a note in every channel's chat would mark them all unread.
  - The log notes the battery at connect and when it has moved 5 points.
- **Tracking** (checked on a device, 2026-10-19, build #77: markers moved with the tracked radio, and ATAK's breadcrumbs drew its track). For companions whose owners have agreed to share their location.
  - Up to 10 companions are chosen on the bridge's screen. While ATAK is connected, each is asked in turn for its position with MeshCore's telemetry request, about every 5 minutes (2, 5, 10, 15 or 30 can be chosen), one request at a time.
  - An answer with a position moves the node's marker in ATAK, which can draw its track. A tracked node shows even if the filters would hide it.
  - The other radio needs a GPS that is on, and its owner must allow base and location telemetry for everyone or for this radio. It sends nothing back otherwise, so "no answer" may mean not allowed or out of range. The screen says which kind of answer each node gave.
  - **A stale contact gives "no answer" every time** (found 2026-10-19). Like a direct message, a request is encrypted between the two radios' own keys, and a node only answers contacts it knows; with an old contact for this radio, the tracked radio ignores every request. An advert from each radio fixed it. The "no answer" line and the Tracking help on the screen now say so.
  - The firmware also answers only when its "base" telemetry permission is allowed, not just location; worth checking first when a node never answers.
  - Decided 2026-10-19: ask only nodes chosen in advance, and leave drawing the track to ATAK. Trails built from adverts were set aside (companions advert only when their owner chooses), and sharing this phone's position was set aside too (it would mean writing the radio's advert location).
- **MECP emergency messages** (built 2026-10-21; checked on a device with builds #103 and #105, 2026-11-17; released in 0.2.0; MECP 1.4.1 in 0.2.1, checked with build #115; MECP 1.5.0 and senders by key built 2026-12-05, not yet released). See "MECP messages" in DESIGN.md.
  - A channel or direct message in MECP form (mecp.radio) is shown in ATAK's chat in English, with the code line kept below it. Drills say DRILL; unknown codes are named.
  - One with coordinates becomes a spot marker, coloured by severity (grey for drills), with the details in its remarks; it stays from 2 hours (ROUTINE) to a day (MAYDAY, URGENT). At most 50, the least serious dropped first. An active beacon (B01) has one moving marker per sender.
  - Opt-in on the bridge's screen: a real MAYDAY with a position also sounds ATAK's emergency alarm, once.
  - Cancels (B03 "I am OK", D04 "sent in error") are acted on only from a direct message, whose sender the radio knows. On a channel anyone can write any name in front of a message, so there a cancel is only noted on the marker it names (CodeRabbit, pull request #26).
  - Decided 2026-10-21: receiving first; sending MECP from ATAK later. English only for now; the MECP table comes in 20 languages.
  - Updated 2026-12-05 to MECP 1.5.0 (meshcore-kotlin #22; submodule at `fcc7c93`), not yet released. Details are read in MECP's fixed order, and one that overlaps a detail already read is skipped, so `47.3769,8.5417 pax` keeps the position instead of reading 5,417 people. A head count or ETA is never a decimal's fraction or a clock's minutes (`1.5 pax`, `14:30 pax`, `@6:30pax`, `14:30h`), and a bare ETA is never a clock's hour (`R03 14:30`). Tags are shown lowercase with `_` as `-` (`#Base_Camp` is `base-camp`); `#_hut` and `~/OK1ABC` stay as text. With a private-use `U` code, the first word is shown as the app's name when it is in MECP's designator form (lowercase letters, digits and `-`, starting with a letter; `REM` is not). 11 new codes, 120 in all.
  - Updated 2026-12-05 (pull request #38): a direct message's MECP sender is known by key, not name; B03 acts only on messages it follows, by the sender's timestamps (D04 too since 2026-12-25, meshcore-kotlin #23: it takes down the sender's latest marker sent before it, not the latest heard, and a repeated D04 does nothing); a beacon sent before one of the sender's last 8 B03s, or, from a contact, before the beacon already shown, is ignored, when the timestamps can be compared (not when one was far ahead of the phone's clock and the other wasn't). A channel beacon is known only by name, so a delayed copy can still move its marker back.
  - Updated 2026-11-19 to MECP 1.4.1 (meshcore-kotlin #15 for 1.4.0 and #17 for 1.4.1; submodule at `0207e42`), released in 0.2.1. Build #113 (MECP 1.4.0) showed "18:45 sender's time" on the Tab Active 3. 1.4.1 adds one rule: a decimal is never read as an ETA (`1.5h` is not 5 hours; MECP issue #46, reported from here). With 1.4.0: `@HHMM` is the sender's local time, shown as sent ("18:45 sender's time"), not UTC; the first ETA by position counts, with no seconds and no decimals; only whitespace and `, . ; : ! ? ' " ( ) [ ] { }` separate a detail; a message over 200 bytes is still read; R03 reads "ETA [time]". The library update also brings meshcore-kotlin #16 (an app may leave messages on the radio), which the bridge does not use: it keeps collecting them.
  - Updated 2026-11-15 to MECP 1.3.0 (meshcore-kotlin #11): ETAs in hours, days and seconds as well as minutes (`R03 45min`, as mesh-client sends them, `1h30min`, `2h`; `30m` is not read), new code M16, a good position after a bad one is found, and the sender's language is shown. When sending is built, ETAs must be written with no space (`45min`, `1h30min`), as 1.3.0 requires.
- **No channel echoes** (checked 2026-10-12). A channel message sent from ATAK did not come back: the `Echo check:` log line never appeared. This matches the firmware, which marks its own flooded packets as seen. The guard stays in place: a received channel message matching one just sent from ATAK (`"<radio name>: <text>"`, same channel, within 15 minutes) is dropped and logged.
- **Never writes to the radio's settings, channels, contacts or clock.**
- **Colorado Mesh branding** (checked on a device, 13 October):
  - App icon: the Colorado Mesh mark with its arc closed into a map crosshair, with a themed-icon version and a matching status bar icon. No ATAK or TAK artwork. Drawn by `docs/icon/make_icon.py`.
  - A navy header with the icon, name, "A Colorado Mesh project" and the version.
  - An About section with the licence and buttons for the source code and coloradomesh.org.

## Design decisions learned on devices

- **Channels are contacts, not GeoChat rooms.** ATAK only sends chat to a contact it can reach (`<contact endpoint="*:-1:stcp">`), and it addresses a reply to that contact, not to the room it was read in. With rooms, the bridge could not tell which channel a reply was for.
- **Bind to 127.0.0.1 explicitly.** `InetAddress.getLoopbackAddress()` is `::1` on Android, and ATAK refused to connect to it.
- **Events are bare `<event>` elements** with no XML declaration, and pings get `t-x-c-t-r` pongs.
- **Stale contacts break direct messages and tracking silently, in both directions.** Channels share a key, so they keep working. A direct message is encrypted between the two nodes' own keys, so if either radio holds an old contact for the other, nothing gets through. The signs in the log are that every try is "flooded" (no path is ever learned) and no "Mesh, direct from" line appears. A flood advert from each radio fixed it in the first test, and again when tracking got no answers (19 October). The bridge itself does not advert, since that is a radio action the user should choose.
- **Android silently ignores frequent Bluetooth scans.** An app that starts more than five scans in 30 seconds gets scans that report nothing, with no error. Combined with a scan button that gave no feedback, this made it seem to need two or three taps. The button now shows that a scan is running, and a second tap stops the scan instead of restarting it. The scanner also counts its starts and says how long to wait.
- **A list redrawn while it is being tapped loses the tap.** During a scan the radio's advert arrives several times a second, and the app redrew the whole list of radios for each one. A tap is a press and a release; when the list was redrawn in between, the button pressed was gone, so nothing happened, and a radio needed several taps. Each radio now keeps one button for the whole scan and only its text changes. Retrying Bluetooth connections (status 133) did not fix this on its own: build #41 had the retries and still lost taps; build #43 fixed the list.

## How work is delivered

- Changes go into `main` through pull requests. Each pull request runs CI (tests and a debug build) and CodeQL, and gets a CodeRabbit review (from 2026-10-18; settings in `.coderabbit.yaml`, which spells out the design rules for it). Merge once they pass.
- Every push to `main` builds again. The debug APK is the `meshcore-tak-bridge-debug-apk` artifact on each run, and the build number in this file is the CI run number.
- A newer push to `main` cancels a CI run still going on an older one, so merging two pull requests in quick succession leaves one cancelled run and one complete build with both.
- Releases: pushing a `v*` tag runs the release workflow, which waits for a maintainer's approval, then builds, signs and drafts a GitHub Release. [RELEASING.md](RELEASING.md) has the procedure; Bud holds the signing key (decided 2026-10-14).
- Each CI build is signed with a new temporary debug key, so a debug build will not install over a different one: uninstall first. Signed releases share one key, so each installs over the last.
- CI and the release workflow use action versions that run on Node 24 (`upload-artifact` v7, `setup-gradle` v6 with its open-source cache). Every action is pinned to a full commit rather than a tag, as CodeQL asks, since the release job can read the signing key; Dependabot proposes updates monthly as pull requests.
- The `takserver` module is plain Kotlin with JUnit tests; CoT events and the mesh picture live in meshcore-kotlin's `tak` module (moved November 2026), tested there. `app` is the Android app, built in code; its only resources are the icons.
- The protocol module and the Bluetooth link moved to [meshcore-kotlin](https://github.com/Colorado-Mesh/meshcore-kotlin), shared with WearMesh, and come in as a git submodule (decided 2026-10-23). CI and the release workflow check it out; after cloning, run `git submodule update --init`. The only change in the move: the shared client takes the name it gives the radio, and the bridge still says `TAKBridge`.

## Still to do

The next steps, in order, are set out in [DESIGN.md](DESIGN.md) under "Development plan" (decided 2026-10-20):

1. ~~A release test checklist~~ Done 2026-10-20: [RELEASE-CHECKLIST.md](RELEASE-CHECKLIST.md), linked from RELEASING.md; first used on the 0.2.0 candidate (2026-11-17), when MECP checks were added.
2. **Toolchain update:** Gradle wrapper (8.11.1 is out of date) and Android Gradle plugin together, target and compile SDK 34 to 36, and room for the system bars on the screen; checked with a debug build on a device.
3. ~~**MECP 1.4.1**~~ Done: released in 0.2.1, 2026-11-20. Next, MECP 1.5.0 and MECP senders by key (built 2026-12-05) are to be released as 0.2.2, once a CI build passes the release test checklist with its new MECP 1.5.0 checks.
4. **Features chosen from users' reports:** MECP reading (built 2026-10-21; sending from ATAK may follow), room server posts, splitting long messages, and tidying replies (a received `@[Name]` shown as `@Name`, and replies to this radio marked). Per-person reply contacts were considered and set aside (2026-10-17): too much clutter in the contact list.

Google Play is not planned until the app is in wider use (2026-10-20); DESIGN.md lists what it will take.

In Claude cloud sessions, `./gradlew` cannot fetch Gradle or dependencies. The plain modules' tests can still be run with the Kotlin compiler and JUnit bundled in a local Gradle install. The app is only compiled in CI. Claude cannot push to the Colorado Mesh organisation yet (the Claude GitHub App is not installed there), so its changes come as patch files that a maintainer applies with `git am` and opens as a pull request.

## Related work in Colorado-Mesh/mesh-client

- PR #1253 (`fix/tak-chat-contacts` on RobertMTalbot/mesh-client) applies the channels-as-contacts finding to mesh-client's TAK chat bridge.
  - CodeRabbit's findings and a main-bundle size failure have been addressed.
  - Still open on 2026-10-13, last changed 12 October. It needs one approving review to merge, and has not been tested against ATAK.
  - mesh-client's main bundle is about 600 bytes under its 640 KiB budget.
