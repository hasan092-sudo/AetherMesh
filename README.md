# AetherMesh 10.44.0 — family mesh: Android • iOS • Windows • Linux • macOS

## Licence

**Proprietary software — © 2026 Shahriar Hasan. All rights reserved.**
No copying, redistribution, resale, sublicensing, modification or reverse
engineering of AetherMesh is permitted without prior written permission from
Shahriar Hasan. See [LICENSE](LICENSE). Third-party components (Tor, ZXing,
fonts) remain under their own licences — see
[THIRD-PARTY-LICENSES.md](THIRD-PARTY-LICENSES.md). In the app: About, and
Settings -> 7 · Privacy & relay -> Licences.

## What's new in 10.44.0 (copy-cost layers round)
- **How copying cost is raised (honest):** licence = legal shield;
  technical layers make reading/repacking slower and riskier, never
  impossible. New in 10.44.0:
  - **Resource-name obfuscation:** layout/widget/wallpaper/style/anim/
    drawable names are now opaque (`w1`, `t1`, `a1`, `s1`...) in the
    shipped APK (verified in the resource table); launcher icon names
    stay conventional as Android requires.
  - **String splitting:** sensitive encoded strings (certificate,
    invite prefix, update URL) are stored as fragments and joined +
    decoded at runtime; no single plain or encoded blob to grep.
  - **Mild control-flow dispatch** in the integrity path (deterministic,
    value-preserving; no hand-rolled bytecode rewriting that could
    break the sold app).
  - **Distributed anti-tamper / integrity self-check:** the same check
    runs from MainActivity, MeshService and the update receiver, so
    removing one does not silence all. Warning only, never blocks owner.
  - **Per-release watermark:** `AM-WM-10.44.0-d083b383` derived in code
    and shipped as `assets/wm144.bin`; a leaked/repacked copy carries
    its release mark, and a missing/changed mark raises the integrity
    score. Shown in Settings -> 7 security summary.
- Nothing removed: QR, Tor/onion, unlimited relay, PTT, video call,
  screen share, licence page, all features present. Same developer
  key, data/protocol unchanged, installs over previous.

## What's new in 10.43.0 (anti-copy hardening round)
- **Tamper check fixed:** the signing-certificate check now recognises the
  real release key (since 10.15.0); genuine copies no longer show a false
  "unknown signing key" warning, repacked copies still warn. The expected
  certificate hash is stored encoded, never as plain text in the app.
- **No plain secrets in the binary:** sensitive strings (relay hosts,
  update URL) stay encoded and the decode key is built from fragments —
  verified by strings scan of the shipped dex: no plain key, no plain
  certificate hash, no plain http/wss URLs, no own class names
  (R8 obfuscation + repackaging; only manifest component names remain,
  as Android requires).
- **Honest runtime warnings:** debugger, Frida/Xposed/LSPosed/Magisk/
  Zygisk hooking, root (su/Magisk paths), test-keys system and
  debuggable (non-release) copies are detected and warned about in-app.
  Warnings inform; they never fake-block the owner.
- Honest limit: reverse engineering can be made harder, never
  impossible on a device the attacker controls. The proprietary licence
  is the legal protection; obfuscation + tamper warnings raise the cost.

## What's new in 10.42.0 (licence round)
- **Proprietary LICENSE added** to the repository root (all rights reserved,
  Shahriar Hasan) with this README notice and an in-app About licence line.
- **Third-party attribution:** THIRD-PARTY-LICENSES.md in the repo, full
  licence texts bundled in the APK assets, and a Licences page in
  Settings -> 7 (Tor BSD-3-Clause, ZXing Apache-2.0, DejaVu/Noto fonts).
- Gemini-gap re-check: public SECURITY/TEST/FIELD docs, honest size cut,
  crypto strengthening and field checklist from 10.41.0 all verified present;
  desktop run scripts aligned to the current version. Nothing removed.

## What's new in 10.41.0 (audit round — honest gaps)
- **Security strength:** encrypted backup PBKDF2 60,000 -> 600,000
  iterations (AMBK3, old backups still restore); app-lock/decoy PIN
  hashing raised the same way with auto-upgrade; relay WebSocket
  handshake verifies the RFC6455 accept proof.
- **Honest size cut:** APK 174.5 MB -> 157.2 MB by removing only
  dead/duplicate assets (18 identical tone copies, desktop-only art,
  unused textures/splash). No feature/wallpaper/map/quality removed.
  Remaining size = 18 scene wallpapers + 4 maps + Tor for 3 CPU types.
- **Public proof docs:** SECURITY/whitepaper, TEST-REPORT and
  FIELD-TEST files are release assets; field-test checklist is in
  Settings -> 6 and the honest security summary in Settings -> 7.
  Established open projects are still ahead on public code, independent
  audit and field testing — stated plainly, not hidden.

## What's new in 10.40.0 (video call verified)
Labelled Call/Video buttons in every private chat; camera uses a supported preview size; video throttled ~5fps for mesh; call media only from your call peer while connected.

## What's new in 10.39.0 (relay proof) + 10.38.0 (premium redesign)
- **Relay once per phone, full strength, unlimited hops:** sender-bound
  dedup stops 1,000 copies at one relay; dedup memory now lasts 366 days
  (never resurrects after auto-delete); flood relay excludes the sender;
  dead-drop re-offer respects its gap; relay TX is full strength at 20%+
  battery so signal resets strong at every hop. Battery tiers: <20%
  self-preserve (nearby-only, heavy paused, SOS passes), 20-50% balanced,
  >50%/charging full.
- **10.38.0:** premium minimal-glass redesign on every screen and the
  ✨ New features card on the home screen (screen share, floating bubble,
  verification & block, call recordings, bio/photo, transfers MB/s).
Nothing removed: QR, Tor/onion, PTT, private/group, map, widget, wave.

## What's new in 10.37.0 (Air-inspired additions, nothing removed)
Everything from before stays — QR add/scan, Tor/onion connect, mesh relay,
PTT, groups, map, all of it. Added (own implementation, inspired by the
Air app's good ideas):
- **Verification code:** Settings -> 7 · Privacy & relay -> Verification
  codes & blocked people. The same 6-digit code shows on both phones;
  compare aloud before trusting a new contact.
- **Offline screen share:** private friend chat -> + tools -> Send & tools
  -> Screen share. Live JPEG frames over the sealed mesh path (offline
  nearby, online/Tor far), Android consent prompt, stop anytime.
- **Floating chat bubble:** Settings -> 3 · Motion & effects (opt-in,
  overlay permission). Draggable over other apps, tap opens AetherMesh,
  long-press hides.
- **Call recording:** during a connected call tap Record call. Both sides
  see a red REC warning (peer gets a recording notice) — record only with
  consent. Recordings: Settings -> 7 · Call recordings (play/delete).
- **Block / unblock:** contact options or Settings -> 7. Blocked people's
  messages, calls and files do not show.
- **Profile bio + photo:** Home profile card -> Bio / Photo.
- **File speed in MB/s** with progress (already chunked/resumable).
Typing indicator already existed and is kept.

## 10.36.0 (permissions never nag)
- **Permissions asked once, never on every entry:** core mesh permissions
  (Bluetooth, nearby Wi-Fi, notifications) are requested one time only.
  Microphone, camera and location are NOT asked at launch — only when you
  use PTT/call, QR scan/video, or map/SOS/compass. If you deny, it stays
  off silently on re-entry; using that feature again explains why and
  offers a direct link to app settings. Status + settings link:
  Settings -> 7 · Privacy & relay -> Permissions.
- **PTT in Local + Voice, no hero box on Home** (from 10.35.0, kept):
  hold-to-talk works in Local, honest send states, full 60s voice,
  wave in the background only, animated logo+wave widget.
- **No hero box on Home:** the whole home hero card is gone — no empty box,
  no boxed logo, no caption. Profile is first, clean serial layout. The
  wave now lives in the background only (full-screen layer behind the
  opaque cards, never blocks touch; speaking still switches it to the
  stronger voice pattern). Animated logo+wave widget and the outside
  launcher logo are unchanged.
- **PTT fixed (Local + Voice):** hold-to-talk is present and working in
  Local, not only Voice. Mic permission now explains itself (grant ->
  "hold PTT and talk", deny -> reason + where to allow), a not-yet-started
  mesh or unset name says so instead of failing silently, the scroll view
  can no longer cancel a hold, VOICE_COMMUNICATION falls back to MIC, a
  full 60-second voice fits the size cap (was failing past ~39s), and a
  blocked send (stealth / no name / no destination) says "not sent"
  instead of pretending it sent.

## 10.34.0 (home card cleaned + animated widget)
- **No boxed logo on Home:** the black-square logo is removed from the home
  card entirely — wave/background only there. The outside launcher logo
  stays exactly the same.
- **Animated logo widget:** Android launcher icons are static by design, so
  the animated logo+wave lives in a home-screen widget (long-press home
  screen -> Widgets -> AetherMesh): same transparent logo, living wave,
  stronger voice pattern while speaking, tap opens the app, PTT/SOS
  shortcuts and real link status. It follows your Logo wave settings.
- Logo transparency fixed everywhere (in-app, preview, wallpaper, widget):
  no black square/container, wave rings fully visible beyond the logo.

## 10.33.0 (logo wave + ultra pro max overhaul + backend)
- **Logo wave (not wallpaper):** living signal rings around the logo on the
  Home (Local) screen, moving on their own like the live-wallpaper preview —
  inside the app. It stays ON in the background (your setting is saved and
  the animation resumes when you return).
- **Voice wave:** while speaking — PTT, TX, RX or a call — the wave switches
  to a stronger voice-reactive equalizer pattern, clearly different from the
  calm idle rings.
- **Make it yours:** Settings -> **3 · Motion & effects** has a live preview
  plus Logo wave ON/OFF, Wave colour (Auto accent/Cyan/Emerald/Violet/Gold/
  Rose/Ice white), Wave speed, Wave glow, Wave size, Voice wave ON/OFF and
  Voice strength. Everything is saved and survives update/restart. Turning
  it OFF leaves one calm ring; you can turn it back ON any time.
- **Ultra pro max visual overhaul, every screen:** aurora + mesh-constellation
  backdrop, palette-aware premium cards/buttons/dialogs/nav/chat bubbles
  (your colour theme now drives every surface; Daylight light theme fixed),
  bigger typography, premium section headers and spacing, status chip,
  theme-driven PTT disc. All 4 styles keep their own character.
- **Backend premium:** relay forwarding on its own bounded thread (store/crypto
  never delays forwarding), SQLite WAL + indexes + cached storage size (UI
  refresh no longer sums the whole store), faster online relink, malformed
  packets counted honestly. Mesh/Tor/link, unlimited relay, battery tiers
  and protocol unchanged — old versions still connect.
- Kept: diagram-first serial organisation (Settings -> App map), launch
  update box + daily background notification, resumable cert-verified update
  download, v1+v2+v3 signing gate, Daylight + Dark/Light Auto, offline map,
  17 features. Installs over 10.15.0+ keeping data (same key/package).

See PROTOCOL-INTEROP.md for the version matrix and how every platform connects. Desktop: ready-to-run JAR (Java 8+, no compile) in desktop/. Apple: Swift source in apple/ (iOS 15+/macOS 12+, compiled by GitHub Actions macOS runners; real iPhone install needs Apple signing/TestFlight).

Display name **AetherMesh** (package `com.shahriar.trimesh`, upgrades 0.3.0/0.2.0/0.1.0).
Original implementation for Shahriar, combining Knit + BitChat + Briar feature
ideas. No code copied from those projects. QR uses ZXing core 3.5.3 (Apache-2.0).

**Engineered by Shahriar Hasan** (permanent About/boot credit in app).

## Core guarantees
- **Unlimited relay/hopping, offline AND online**: no hop/TTL/distance cap
  anywhere. Hop count is counted/displayed only; loop prevention is packet-ID
  dedup (bounded seen-cache = memory management, not a range cap).
- **Transports**: BLE mesh, LAN UDP family transport (same Wi-Fi, desktop interop), Wi-Fi Direct (discovery+group+TCP sockets),
  Wi-Fi Aware publish/subscribe where hardware supports it, Meshtastic/LoRa
  BLE bridge (protobuf PRIVATE_APP; untested without hardware), and opt-in
  online fallback over public Nostr relays (OFF by default).
- **Online fallback**: signed Nostr kind-30078 events carry mesh packets;
  relays act as mailbox/dead-drop. No own server/database needed. First-seen
  packets re-publish with hops+1 — unlimited online hopping. Tor is not
  included (no embeddable Tor client in this offline toolchain).
- **Background relay**: foreground service (START_STICKY, stopWithTask=false)
  keeps relaying after a Recents swipe; boot/update receiver + restart alarm;
  battery-exemption request flow in Settings. Force Stop/uninstall stops it
  (Android OS rule).
- **Fastest-route mapping** across transports; flood + dead-drop fallback.
- **E2E encryption (private)**: DM (sealed sender, ephemeral ECDH + AES-256-GCM),
  private groups, PIN channels, and voice/photo/file/GPS/check-in sent to them.
  Relays/servers carry ciphertext only. **Public (labelled)**: Nearby, forums,
  frequency, location-area channels.
- **Adaptive power + cross-rate catch + auto-connect (0.5.0)**: charge
  <20% (not charging) = VERY low charge use: BLE scan 2s per 20s (10%
  duty, sleeps between bursts), advertise LOW_POWER mode + LOW TX,
  hello every 120s, Wi-Fi discovery every 120s, relay batched 2s
  (ack/seen included), heavy relay paused, UI effects OFF (static
  frame), wake lock max 2.5s per signal and never held, adaptive TX
  minimum reliable power — charge saved. 20-50% balanced. >50% or charging = high-rate
  continuous low-latency scan that catches sparse low-charge phones.
  Wire format/channel identical at every tier, so any phone catches any
  phone regardless of rate; the tuner frequency is a logical public
  channel only and never blocks relay/DM (PIN channels stay PIN-gated).
  Discovered AetherMesh phones auto-connect (BLE GATT + Wi-Fi Direct/
  Aware) with no manual pairing/tap and auto-reconnect with backoff;
  link counts show established links only.
- **Low-charge nearby-only relay + fresh re-send (0.6.0)**: below 20%
  (not charging) a phone relays only to/from nearby strong-signal
  neighbours (BLE RSSI >= -75 dBm; established Wi-Fi Direct/Aware links
  count as nearby; online/LoRa are far transports). Far/weak neighbours
  are skipped to save charge and the packet stays in dead-drop
  store-and-forward until a nearby link or charge recovery — never lost.
  Own outgoing messages and SOS always attempt; incoming DM to self is
  always accepted; >=20%/charging relays to everyone. This is a battery
  choice, NOT a hop cap — hopping stays unlimited. UI shows
  "Low charge: nearby relay only". Every relay re-originates the packet
  as a fresh transmission, so signal strength resets to full at every
  hop (it does not stay weak hop after hop); adaptive TX matches power
  to neighbour distance (close = low power, far = high; short bursts,
  batched at low charge) so very little charge is used. Phone radio
  maximum power is hardware-limited. **Data never changes**: payload/
  ciphertext is byte-identical through relay (only hop/route metadata
  changes; unit-tested across 1000 hops), chunk SHA-256 integrity
  rejects altered packets, private payloads also carry AES-GCM tags.
- Saved contacts are **never auto-deleted** (manual delete / panic wipe only).
- **UI**: flagship dark HUD #070B12, hexagon logo, Mesh Radar, 3D PTT +
  live waveform, rotary frequency dial, chat bubbles, animated boot
  (hexagon draw-on + staggered HUD reveal), and full customization —
  7 visual styles (Origin Glass/Water liquid-glass + flowing water,
  Water Glass, Only 3D, Samsung Flat, 3D+Flat Mixed, Water Bubble,
  Night-Vision), intensity slider, 5 accent themes re-skin the whole UI.
  Every touch animates (water ripple at touch point + jelly/spring scale
  + glow + elevation + haptic); dialog/screen/channel/bubble transitions
  animated; battery <20% reduces effects. The Recents swipe-close
  animation itself is OS-controlled and cannot be customized.
- **Identity**: first-run setup + always-visible My Profile card to set
  own name + numeric ID; Add Person form takes name + ID together;
  search people by name or ID (saved + nearby) and tap to DM/PTT;
  QR/full ID carries name + ID + key. People show as Name #ID.

## Build
Temurin JDK 17 + Android SDK 34 under `~/workspace/toolchain/`.

    ./build.sh   # unit tests -> javac -> d8 -> aapt2 -> zipalign -> apksigner

Output: `build/AetherMesh-0.6.0-debug.apk` (debug-signed, minSdk 26).
iOS: see `ios/README.md` — Swift skeleton, NOT compiled (needs a Mac).
