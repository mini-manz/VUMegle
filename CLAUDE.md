# VUMegle (Omegle-style random video chat): project notes

Handoff file. Read this first when continuing the project in another chat or tool.

> **Review added 2026-11-27:** see "Review (2026-11-27): bugs and fixes" at the bottom (short, in priority order). Items 1 (ghost searchers), 2 (Spark quota) and 3 (relay privacy) were applied to `index.html` the same day and are untested; nothing else was changed, so the notes below still describe the code as it is, apart from items 1 to 3 and the corrections listed at the end of the review.

## What it is
A single-page site (`index.html`, no build step) that pairs random strangers for live video, audio and text chat. Static hosting (GitHub Pages) plus Firebase. Name: **VUMegle**. GitHub repo: https://github.com/mini-manz/VUMegle (Pages address is normally https://mini-manz.github.io/VUMegle/).

Files in `E:\Claude\Omegle\`:
- `index.html`: the whole app (HTML + CSS + one `<script type="module">`)
- `firestore.rules`: Firestore security rules (queue, rooms, signals, reports)
- `database.rules.json`: Realtime Database rules, only needed for the optional relay fallback
- `SETUP.txt`: setup and testing steps, what is stored where, limits
- `CLAUDE.md`: this file

## Status
- Written but **never run by the author (Claude)**. Everything is untested until the owner tries it. First checks: do two browsers match, does video appear.
- Firebase project: `vumegle` (new, dedicated project; config is in `index.html`; Realtime DB URL `https://vumegle-default-rtdb.firebaseio.com`). The site uses Firebase Anonymous auth. Analytics from the console snippet is not used.
- The relay fallback is wired to the Realtime Database URL above. It only works once `database.rules.json` is published in the console (SETUP.txt, "OPTIONAL: FIREBASE RELAY"). Set `RELAY_DB_URL = ""` to turn it off.
- Console to-do for the new project: enable Anonymous sign-in, create Firestore, publish `firestore.rules`, publish `database.rules.json`, add `mini-manz.github.io` as an authorized domain, and create two composite indexes on the `queue` collection (`status` + `ts`, and `status` + `lang` + `ts`; see review item 1). Create the indexes BEFORE putting the updated `index.html` on any site, or matching fails until they finish building.

## Architecture
1. **Auth**: `signInAnonymously`; `uid` is the identity. Two tabs of one browser share a uid, so test with two profiles or devices.
2. **Matchmaking (Firestore)**: each searcher writes `queue/{uid}` (`status: waiting`, heartbeat `ts` + `exp` every 60 s, `HB_MS`). Of any two people the one with the larger uid does the claiming, in a transaction that creates `rooms/{id}` (`users`, `a` = smaller uid, `b` = claimer) and flips both queue docs to `matched`.
3. **Call (WebRTC)**: role `b` (claimer) creates the offer, role `a` answers. Signalling goes through `rooms/{id}/signals` (docs `{from, kind, data}`; kinds `offer`, `answer`, `ice`). Video and audio are normal tracks. Chat, mic/cam state, pings and `bye` go over a data channel as JSON (`msg`, `state`, `ping`, `bye`). Once connected, signalling listeners are dropped after 3 s and role `b` deletes the room and signals.
4. **Quality presets** (`QUALITY` in the script): 64, 256, 480p, 720p, 1080p, 4K with lower fps at higher sizes. Applied to `getUserMedia` constraints and to the sender (`maxBitrate`, `maxFramerate`, `scaleResolutionDownBy`) in `tune()`. Changeable mid-call.
5. **Permissions**: camera and mic are requested separately (`acquire`), so denying one doesn't block the other. Camera denied: text chat still works, the stranger sees a "Camera Off" tile.
6. **Saved in localStorage** (`omg_settings`): cam, mic, quality, 18+ tick. `omg_room` remembers the current room so a crashed tab can clean it up.
7. **Fallback relay (optional)**: if a direct call fails (20 s timeout, ICE failure, or a setup error), `p2pFailed(s)` calls `startRelay(s)` when `rdb` exists and the peer uid is known. Otherwise it says "Couldn't connect" and searches again.
   - Path: `relay/{roomId}/{uid}/{pushId}` = `{t, d}` (`relay/{key}/{uid}/{pushId}` when the room doc has a `key`, see item 3). Each side writes under its own uid and listens with `onChildAdded` on the other's node.
   - `t: "v"` video: JPEG data URL from a canvas, max 160 px wide, 3 fps, quality 0.45, shown in `<img id="rimg">`.
   - `t: "a"` audio: 8 kHz mono, µ-law style 8-bit, 2000-sample chunks (250 ms), base64. Captured with a ScriptProcessor, played with scheduled AudioBufferSources and a small jitter buffer. Needs the shared `AC` AudioContext, which is created and resumed on the Start and Enter clicks (`ensureAC`).
   - `t: "j"` JSON: `msg`, `state` (also sent every 5 s as the heartbeat), `bye`.
   - Each pushed item is removed after 4 s; `onDisconnect(...).remove()` clears a person's node if they vanish; `relayStop` removes it on leaving. No heartbeat for 20 s means the peer is treated as gone.
   - `peerSend()` sends over the relay or the data channel depending on `S.relay`. `peerGone()` ignores peer-connection events once in relay mode.
8. **Reports**: a Report button writes `reports/{id}` (`by`, `against`, `room`, `reason`). Only the admin email in `firestore.rules` can read them. No chat or video is stored, so reports have no evidence attached.

## Important decisions and why
- **WebRTC instead of base64 frames through Firestore**: the free plan's write limits would be hit within minutes and it would be laggy. The owner asked for a Firebase fallback after this, which is the Realtime Database relay (cheaper per message than Firestore writes, designed for small frequent updates), kept small on purpose.
- **Nothing is logged**: chat, video and audio are never saved. Keep it that way unless the owner asks.
- This project is separate from the owner's older Firebase project, so these rules don't affect any other site.

## Known limitations and risks
- **Owner will NOT upgrade to the Blaze plan.** Everything must work on the free Spark plan. Don't add Cloud Functions, Cloud Storage uploads, or anything else that needs Blaze. See "SPARK (FREE) PLAN LIMITS" in SETUP.txt; the Firestore daily caps (20K writes/day) are the first limit likely to bite, so cutting writes per match (e.g. batching ICE candidates) is the next optimisation if needed.
- **Presence + stats** (Firestore, no server): `presence/{uid}` heartbeat every 4 min, online = docs with `ts` in the last 10 min, counted with `getCountFromServer`. `stats/main` holds `total` (once per browser) and `h` (10-minute buckets, one count per browser per 30 min, pruned after ~25 h); last hour/6 h/24 h are summed client-side from one doc read. Tunables and an off switch (`SHOW_STATS`) are at the top of that section in `index.html`. It is the biggest consumer of Spark write quota, so watch it. Realtime Database is deliberately NOT used for presence because of its 100-connection cap.
- **Profile, speaking outline, Esc key** (all in `index.html`, section "profile, speaking indicator, Esc key"): profile (name, age 18-99, gender, bio up to 500 chars, 96x96 JPEG photo) is stored in `settings.prof` in localStorage and sent to the stranger as `{t:"profile"}` over the data channel (or the relay's `j` messages, resent every 15 s there). Anything received goes through `cleanProfile()` before display (length limits, JPEG data-URL only, text via textContent). A photo is shown in place of "Camera Off" for both sides. Speaking outline = Web Audio analysers (own mic, WebRTC remote track, or decoded relay audio). Esc presses the single `#go` button, which has stages: idle "Start" > active (searching/connecting/connected) "Stop" > first press shows "Really?" (3 s) > second press stops and returns to "Start"; after the stranger leaves it reads "New chat" (1 press). There is no separate Stop or Next button. The visitor stats block lives inside the remote overlay (`#rOv`) and only shows while idle/searching.
- **Many sites, one codebase.** The owner serves the same code from several different domains, because many people can't reach github.io. Per the owner, the other sites hold only a tiny loader page (a `<script>` that `fetch`es `index.html` from `raw.githubusercontent.com/<user>/<repo>/refs/heads/main/index.html` and `document.write`s it), so updating the GitHub repo updates every site once caches expire (a few minutes) and there is only one real copy. A visitor's browser must still be able to reach raw.githubusercontent.com. All copies share one Firebase project. Authorized domains are only enforced for redirect-based sign-in, so anonymous auth should work anywhere. Iframes need `allow="camera; microphone"`.
- Strict networks (mobile, school, work) block direct calls. A TURN server (slot at the top of the script, `ICE_SERVERS`) is the full-quality fix. The relay is the free, low-quality fix.
- Relay bandwidth is about 20-30 KB/s each way per person, so roughly 100 person-hours a month on the free Realtime Database plan.
- The two sides switch to relay independently, each on its own failure or 20 s timer, so there can be a few seconds of mismatch. The 5 s state heartbeat is what covers this.
- Relay rules can't verify room membership (that lives in Firestore); the protection is the unguessable relay path: the room's random `key` (`RELAY_KEY`, item 3), or the room id, which is NOT secret, when a room has no key.
- Direct calls reveal each person's IP to the other. The 18+ screen says so. The 18+ tick is a notice, not verification.
- Anonymous ids reset when browser data is cleared, so there is no real banning.
- `ScriptProcessorNode` is deprecated but works everywhere; an AudioWorklet would need a separate module file, which breaks the single-file design.

## Ideas not done
- Interest tags or country matching; text-only mode; auto-reconnect after a dropped call.
- A TURN server (e.g. a paid TURN service, or self-hosted coturn).
- Moderation, such as an admin page that lists reports.
- A Firestore TTL policy on `exp` (see SETUP.txt step 5).

## Testing checklist
1. Normal window + Incognito window (or two devices), both on the https or localhost page.
2. Both click Enter on the 18+ screen, allow camera and mic, then Start. They should match within a few seconds, with video and audio both ways.
3. Chat both ways. Toggle Cam and Mic. Change quality mid-call. Press Next and Stop.
4. Close one tab mid-call: the other should show "Stranger left the chat" and keep the chat readable.
5. Relay test (after enabling it): see SETUP.txt, relay step D.

## Review (2026-11-27): bugs and fixes

Read-only review of `index.html`, `firestore.rules`, `database.rules.json` and the notes above. **Only items 1 to 3 have been applied so far (`index.html` only); no rules have been changed.** If you only do four things, do items 1 to 4, one at a time, with small diffs. Nothing here needs Blaze.

Before changing anything:
- `index.html` is hosted as separate copies on several sites, and a client change only reaches the copies you update. Update every copy. Where two copies have to agree (the ICE batching in item 2 and the relay key in item 3), ship the receiving side first. (Owner's setup: other sites load `index.html` from the GitHub repo, so there is one real copy; the staging only matters for tabs that were already open during the update.)
- The rules, the index and the snippet below are untested. Try them with two or three browser profiles (or the emulator / Rules Playground) before publishing.

### Do first
1. **Ghost searchers.** A closed tab can leave its `queue` doc as `waiting` (the `pagehide` delete isn't reliable, and the TTL policy is optional and slow). **STATUS: applied to `index.html` on 2026-11-27, untested.** In `startSearch`: the waiting query now has the `ts` freshness filter (`FRESH_MS`, 150 s since item 2) and is rebuilt every 2nd heartbeat (the cut-off is fixed when a listener starts); the heartbeat (`HB_MS`, 60 s since item 2) refreshes `exp` and recreates the doc on `not-found`; a failed waiting query logs the error (with the index link) to the console only; if the index is missing (`failed-precondition`) it falls back to the plain query without the `ts` filter so matching still works, and any other error shows a short friendly status line. In `joinRoom`: no signal from the other side after 12 s calls `startSearch()` (`s.heard`). Needs the two composite indexes listed under the console to-do above. Original description follows.
   - The waiting query is `limit(25)` by doc id with no freshness filter (only a client-side 50 s check), so 25 or more ghosts with low ids can hide every live user.
   - If you claim a ghost you wait 20 s, switch to the relay with nobody there, then wait 30 s more for "Stranger disconnected". That is about 50 s of nothing, then a manual New chat.
   - Fix: add `where("ts", ">", Timestamp.fromMillis(Date.now() - 60000))` to the waiting query (Firestore will ask for a composite index; use the link in the console error). In `joinRoom`, if no signal at all has arrived from the other side after about 12 s, call `startSearch()` instead of going to the relay. Make the heartbeat refresh `exp` too, and recreate the doc if `updateDoc` fails (once the TTL deletes it, a long search is invisible while the screen still says "Looking for someone...").
2. **Spark quota.** When a daily cap is hit, matching stops until it resets. Look at Firestore > Usage first to see whether reads or writes are closest to the cap. **STATUS: applied to `index.html` on 2026-11-27, untested.** Heartbeat is now 60 s (`HB_MS`) and the freshness checks 150 s (`FRESH_MS`, also used by the "searching now" count); `STATS_EVERY` is 5 min (the poll guard is half of it). ICE batching is ON (`ICE_BATCH = true`, `ICE_BATCH_MS` 400; switched on 2026-11-27 because every site loads the one GitHub `index.html`, so no older copy has to keep working). Receivers accept an array or a single object. A tab opened before the update may fail to connect until it is refreshed. If calls stop connecting, set `ICE_BATCH = false` first. Original description follows.
   - The queue heartbeat is every 20 s per searcher, and each heartbeat is also a read for every other searcher's listener (N searchers cost about N squared reads per 20 s). Use 60 s, and widen the 50 s freshness checks to 150 s.
   - Every ICE candidate is its own Firestore write, typically 10 to 30 per match, plus the same number of cleanup deletes. Batch them: collect for about 400 ms and send one `ice` doc holding an array. Make receivers accept an array or a single object first.
   - Stats polling is 3 count queries plus 1 doc read every 2 min per open page, roughly 120 reads an hour (SETUP.txt says about 40). Set `STATS_EVERY` to 5 min, or `SHOW_STATS = false`.
3. **Relay privacy, two holes.** **STATUS: applied to `index.html` on 2026-11-27, untested.** Hole 1 (unchecked `i.src`) is closed: only a JPEG data URL under 30,000 characters is shown, and relay audio packets over 4,000 characters are dropped (`relayPlay`). Hole 2 (guessable relay path) is ON (`RELAY_KEY = true`, switched on 2026-11-27): the claimer writes a random `key` into the room doc, every client reads it (32 hex characters, validated by `goodKey`) and uses `relay/{key}/{uid}`, falling back to the room id when there is none. A tab opened before the update listens on `relay/{roomId}` and will not see the other side's relay until it is refreshed. If the relay stops working between two people, set `RELAY_KEY = false`. `database.rules.json` is unchanged. Item 4's rooms rule must allow the `key` field. Original description follows.
   - In `startRelay`, `i.src = m.d` is unchecked, so a peer can send `https://their-server/x.png` and learn your IP even in relay mode. Accept only `/^data:image\/jpeg;base64,[A-Za-z0-9+\/=]+$/` under about 30,000 characters.
   - The relay path is `relay/{roomId}/{uid}`, and any signed-in user can read the room id and both uids from the `queue` docs while a match is made, so anyone can read a relay call. Put a random `key` (`crypto.randomUUID()`) in the room doc in `tryClaim`, read it in `joinRoom` (it already reads that doc) and use `relay/{key}/{uid}`. Fall back to the room id when there is no key. `database.rules.json` needs no change.
4. **Forged matches (rules).** Any signed-in user can flip any waiting `queue/{uid}` to `matched` with any `room` string, so one script can put every searcher into a dead-end 20 s loop. This hardening works with the current client, because the room is created in the same transaction. Inside the parentheses of the second branch of `allow update` in `match /queue/{uid}`, use:
   ```
   resource.data.status == "waiting"
   && request.resource.data.status == "matched"
   && request.resource.data.diff(resource.data).affectedKeys().hasOnly(["status", "room"])
   && request.resource.data.room is string
   && getAfter(/databases/$(database)/documents/rooms/$(request.resource.data.room)).data.a == uid
   && getAfter(/databases/$(database)/documents/rooms/$(request.resource.data.room)).data.b == request.auth.uid
   && get(/databases/$(database)/documents/queue/$(request.auth.uid)).data.status == "waiting"
   ```
   On `rooms` create, also require `b == request.auth.uid`, `users == [a, b]` and `keys().hasOnly(['users','a','b','created','exp','key'])`. This only stops the cheap version. Rules can't rate-limit, so a determined attacker can still burn the daily quota with spam writes. The real defense on Spark is App Check (start in monitor mode, and check its current free limits first).

### Smaller things
5. Two tabs in one browser share a uid. Opening a second tab runs `dropQueue()` and `cleanupRoom(omg_room)`, which cancels the first tab's search or call setup (closing it does too). Detect it with `BroadcastChannel` and show "already open in another tab".
6. Esc isn't a user gesture, so a returning visitor who only presses Esc can get a black remote video or no sound (`play()` blocked, `AudioContext` still suspended). On a `play()` failure show "Click to enable sound" and resume on the next click.
7. Incoming chat has no cap, so a stranger can flood the log and freeze the tab. Keep the last 200 or so messages and drop more than about 10 a second.
8. The welcome text and the testing checklist mention a **Next** button that doesn't exist (skipping takes Esc, Esc, Esc). Fix the copy, or make the second press while connected go straight to a new search.
9. The Google Fonts stylesheet blocks rendering, so where it is dropped the page can stay blank for a long time. Load it with `media="print" onload="this.media='all'"` (it is only needed for the emoji in the language list).
10. The mic defaults to "Full (unfiltered)" (no echo cancellation), so anyone without headphones gets feedback. Consider "Clear" as the default.
11. Reports: validate in rules (`by == request.auth.uid`, known keys, `reason` up to 300 characters). `prompt()` can be blocked in embedded iframes, so reports fail silently there; use a small in-page box.

### Not code, but worth deciding
Random video chat with a tick-box 18+ check, no moderation and no evidence kept on reports is the pattern behind the child-safety lawsuits that ended Omegle in 2023. At least consider: text first with video as an opt-in, a stronger report flow, and reading up on the reporting duties for illegal content that apply to you (for example NCMEC reporting in the US). That is the owner's call; nothing above changes it.

### Corrections to the notes above
- "The protection is the unguessable room id" (relay rules) is not true; the room id is readable by any signed-in user. It is replaced by a secret `key` now that `RELAY_KEY = true` (item 3).
- SETUP.txt says relay mode hides IPs; that holds once the item 3 image check is deployed.
- SETUP.txt puts stats reads at about 40 an hour per idle page; it was closer to 120 until item 2 (now about 50 with `STATS_EVERY` = 5 min).
- Testing checklist step 3 says "Press Next"; there is no Next button (item 8).

### Quick check after items 1 to 4
Three browser profiles: close one tab mid-search and the other two should still match within about 15 s. From the console, try `updateDoc` on someone else's queue doc with a made-up room; it must be denied.

## UI + presence changes (2026-11-30, untested)
- Layout: two videos side by side (you on the left, stranger on the right, `settings.swap` flips it). A drag bar `#vsplit` between them sets the split (`settings.split`, 0.15 to 0.85, double-click resets). Self view can be hidden with the eye button on your tile (`#hideself`), restored with `#showself`.
- Chat is hidden on load. `#chatbtn` toggles it and shows an unread badge (`unread`, `updateBadge`, `setChat`). The panel is `position:fixed`, draggable by its title bar and resizable by its corner (`settings.chatPos`, `settings.chatSize`, `placeChat`, `dragBy`).
- Share screen: `local.s` holds the screen track; `vtrack()` is what is actually sent (screen if sharing, else camera). Stops automatically when the call ends (`setMode`). Video only, no system audio.
- Settings panel (`#setpanel`, draggable): bubble size and width, 7 colors + presets (CSS variables `--bg --card --fg --ac --me --them --btx`, set in `applyTheme`), swap sides, mirror, video fit, floating self size, "show my name in the online list". Everything is saved in `omg_settings`.
- Presence docs now also hold `name` (the profile name, or "" if hidden or unset). `PRESENCE_WINDOW` is 6 min (was 10) so closed tabs drop out sooner; pings are still every 4 min (no extra writes). The online number refreshes every `ONLINE_EVERY` (2 min, one count read, also during calls); searching / in calls / visitor stats still refresh every `STATS_EVERY`. Clicking the online chip lists the presence docs (one read per online person, throttled to once per 5 s, auto-refresh every 30 s while open). "In calls" counts people, so one call = 2. `firestore.rules` needed no change (presence is readable by any signed-in user and has no field list).
- Typing indicator (2026-11-30, untested): `{t:"typing", on:true/false}` over the data channel or the relay's `j` messages. Sender: `input` listener on `#msg`, at most one message per 2.5 s while typing, one `on:false` after 3 s idle or when the box is emptied, nothing extra on send (the message itself clears it). Receiver: `peerTyping` / `hideTyping` show three bouncing dots in `#typing`, a fixed 26 px strip between `#log` and the input, so the message list never changes size and autoscroll is unaffected; it also hides after 5 s with no update, on a message, on `clearChat` and on leaving `connected`. Setting `showTyping` (Settings > Privacy) stops you sending it.
