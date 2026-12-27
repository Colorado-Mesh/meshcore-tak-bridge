# Release test checklist

Run this on every release candidate before tagging it, as step 1 of [RELEASING.md](RELEASING.md) says. It takes about 15 to 20 minutes, and checks on a real device everything the unit tests cannot: Bluetooth, ATAK, and the mesh itself.

Copy the list into the pull request that sets the new version, tick it as you go, and note anything odd. A box that cannot be ticked is either a bug to fix before the release or a known problem to name in the release notes.

## What you need

- The candidate: the debug APK from the CI build of `main` you mean to release (the `meshcore-tak-bridge-debug-apk` artifact). Debug builds are signed with a different key, so uninstall the release first, or use a second device.
- ATAK, with a TAK server at `127.0.0.1`, port `8087`, TCP, SSL/TLS off.
- Your companion radio, and a **second companion radio** in range, where you can read and send messages (in the MeshCore app on another phone, say).
- For MECP: a way to send MECP text from the second radio (typed by hand, or from mesh-client). Use a private test channel or a direct message, never a real MAYDAY on a public or emergency channel.
- On the second radio, for tracking: its GPS on, and base and location telemetry allowed for your radio. If the two radios have not swapped adverts recently, send a flood advert from each first; an old contact on either side makes direct messages and tracking fail silently.

## Record

| | |
| --- | --- |
| Version and build | 0.x.y, CI build # , commit |
| Device and Android version | |
| ATAK version | |
| Radio and firmware | (the bridge's log shows the firmware at connect) |
| Date and who ran it | |

## 1. Start and connect

- [ ] Start the bridge. The notification appears and the screen says "Running on 127.0.0.1:8087, Waiting for ATAK".
- [ ] Scan, then tap your radio once. It connects on the **first** tap, and the scan list clears.
- [ ] The radio line shows its name, the number of channels, and nodes on the map.
- [ ] Within a few seconds, "Battery: about N% (x.xx V)" appears under the radio, and the notification shows the radio's battery too.
- [ ] The log shows the firmware, contacts and channels, with no errors.

## 2. ATAK

- [ ] ATAK connects to the server (green), and the bridge says "ATAK connected".
- [ ] For a minute after connecting, ATAK shows no server errors: no "Failed to get server contacts", nothing about invitations, groups or missions.

## 3. The map

- [ ] Nodes appear: companions as team members in the chosen team colour, repeaters and room servers as installations (with the chosen icon, if one is set), sensors as sensors.
- [ ] Untick a node type: its markers leave the map within a few seconds. Tick it again: they come back.
- [ ] Change "Hide nodes not heard for", and the map follows.

## 4. Channels

- [ ] Every channel on the radio is in ATAK's contacts, starting with `#`, private channels with a lock.
- [ ] A message sent on a channel from the second radio arrives in that channel's ATAK chat, with the sender's name.
- [ ] A message sent from ATAK to a channel contact arrives on the second radio, and appears only once in ATAK.
- [ ] A message longer than the limit (paste in a long paragraph) is not sent, and a "Not sent: too long for the mesh" note appears in the chat.

## 5. Replies

- [ ] In a channel where the second radio has spoken, `@` and the first few letters of its name, then a message, arrive on the second radio as `@[Full Name] message`.
- [ ] `@@ thanks` replies to whoever spoke last on that channel.
- [ ] `@` with letters that match more than one recent name sends nothing, and a "Not sent: @… matches …" note lists them.

## 6. Direct messages

- [ ] A message from ATAK to the second radio's contact arrives there, and in ATAK it gets the **delivered** check mark beside its time.
- [ ] A direct message from the second radio arrives in ATAK, in a chat with that companion.
- [ ] With the second radio switched off, a direct message from ATAK ends, after 3 tries (up to a minute or two), with a "Not confirmed: no acknowledgement …" note. Switch it back on.

## 7. MECP

Send each of these from the second radio, on a test channel or as a direct message.

- [ ] `MECP/0/D01 M01 P05 39.99,-105.13` arrives in ATAK's chat starting `DRILL`, in English with the code line below, and a **grey** marker appears at that position. No alarm sounds.
- [ ] `MECP/2/R02 R03 45min` shows "Help coming · ETA 45 min".
- [ ] `MECP/3/L04 Gipfel erreicht @de` ends with "“Gipfel erreicht” (German)".
- [ ] `MECP/3/L06 @1845` shows "Running late · 18:45 sender's time", not UTC (MECP 1.4.0: the time is the sender's own).
- [ ] `MECP/2/R02 R03 1.5h 45min` shows "Help coming · ETA 45 min", with `1.5h` left as text, not read as 5 h (MECP 1.4.1).
- [ ] `MECP/1/M16 P05 39.99,-105.13` shows "Medical supply drop needed" and an **orange** marker.
- [ ] `MECP/0/D01 M01 39.9900,-105.1300 pax` shows a grey marker at that position and no head count, with `pax` left as text, not "1300 people" (MECP 1.5.0: coordinates are read first).
- [ ] `MECP/2/R02 R03 14:30` shows "Help coming · ETA [time] · “14:30”", with no ETA figure, not "ETA 14 min" (MECP 1.5.0: a clock time is not an ETA).
- [ ] `MECP/2/W07 #Base_Camp` shows "Tornado · incident #base-camp" (MECP 1.5.0: a new code, and tags in lowercase).
- [ ] `MECP/0/D01  M01  B01  39.99,-105.13`, with **two spaces** after `D01`, after `M01` and before the position, starts `DRILL`, lists the beacon ("Automated distress beacon active, sender may be unresponsive") and puts a **grey** marker there. Then send `MECP/0/D01  M01  B01  39.98,-105.12`: the same marker **moves** there, and no second marker appears. Only a B01 read as a code gives one moving marker per sender, and codes run unbroken from the start, so B01 counts only if `D01` and `M01` were read as codes across the double spaces too; a code left in the free text is still named, but each message would get its own marker (MECP 1.6.0: any run of spaces separates the codes). Before 1.6.0 neither message was MECP at all.
- [ ] `MECP/3/L06 @1430,4pax` shows "Running late · 4 people · 14:30 sender's time" (MECP 1.6.0: the time's `0` does not make `0,4` a decimal).
- [ ] `MECP/1/C09 #hut-3` shows "Send police · incident #hut-3", and `MECP/1/R08 C08 #hut-3` "Police coming · Rendezvous at · incident #hut-3" (MECP 1.6.0: new codes).
- [ ] `MECP/3/L15` (no position) appears in chat only, with no marker.
- [ ] Optional, only if "Sound ATAK's emergency alarm for a MAYDAY with a position" is ticked, and only as a direct message: `MECP/0/M01 P05 39.99,-105.13` sounds ATAK's alarm once, and `MECP/2/B03` from the same radio cancels it.

## 8. Tracking

- [ ] Under Tracking, choose the second radio. Its line shows "at lat, lon (time)" within a few seconds, and its marker moves to that position.
- [ ] Moved with ATAK's breadcrumbs on for that contact, it leaves a track (or check, over a longer run, that the position updates each interval).
- [ ] Disconnect ATAK (or close it). The screen says "Paused until ATAK connects". Reconnect: the node is not asked again at once, only when its interval comes round.
- [ ] Untick the node, and its line goes.

## 9. Staying up

- [ ] Switch your radio off. The radio line says "Lost …" and "Trying again in N s", and the battery line goes. Switch it on: the bridge reconnects by itself, and ATAK's picture is still there.
- [ ] Turn the screen off for 5 minutes, or switch to another app. The bridge is still running and connected when you come back.
- [ ] Stop the bridge. ATAK shows the server as disconnected, and the notification goes.

Longer use is covered by the overnight run that RELEASING.md, step 1, recommends for picking the candidate; if there was none, note that in the record. The low-battery alert is not checked here; it shows the first time a radio runs down to 20%.

## 10. After tagging: the signed release

- [ ] The release run's summary shows the certificate SHA-256 `f59a5a05f3924b8e0dd2cc24aeb4f11405875d966d68bc25c2bbae9d38a7e554`.
- [ ] Uninstall the debug build, reinstall the previous release, set up a radio and a tracked node, then install the new release from the draft over it. It installs as an update, and the radio, map settings and tracked list are all still there.
- [ ] It connects to the radio, and ATAK shows the mesh, as in steps 1 and 2.

Then publish (RELEASING.md, step 7).
