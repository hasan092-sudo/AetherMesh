# AetherMesh 10.30.0

Engineered by Shahriar Hasan. Offline walkie-talkie + Direct-ID messenger + tactical mesh. Opens straight to home (no intro), offline map, four styles (Origin Glass/Water, Liquid Glass, Only 3D, 3D+Glass), per-style action effects, no floating overlay, no camera motion.

## App map (diagram-first organisation)
Header (every tab): ☰ Menu | AetherMesh + status | ⚙ Settings
1 Local — Profile → Search/Add → Frequency/Scan/Area/Open chat → Nearby → Chats
2 Private — People, Add person, Scan QR, Add by onion → Your people → Private chats
3 Group — New private group, Join, Invite link, PIN, Forum → Your groups → Group chats
4 Voice — Channel → PTT → Hands-free → TX/RX/RELAY → Replay
5 Settings — 1 Appearance → 2 Visual style → 3 Motion & effects → 4 Sounds & touch → 5 Logo/wallpaper/widget → 6 Data & update → 7 Privacy & relay
Chat — Messages → Composer (+ tools: Safety / Mesh / Chat / Send & tools)
In-app: Settings → 6 · Data & update → App map.

## New / fixed in 10.30.0
- Seamless update: big update box on launch (version + changelog + one-tap Download & install), daily background check with notification, resumable download (Retry continues where it stopped), What's New shown once after updating. Honest Android limit: the whole APK downloads and installs over the old app (no partial install outside Play); contacts, identity and data stay saved.
- Bug audit fixes: translucent cards in 3 styles made fully opaque (overlap/ghost root), theme-matched solid background (light themes no longer forced dark), stale "AM" labels renamed to AetherMesh (widget/wallpaper/settings), stale update text corrected, desktop package version aligned.
- Premium polish kept: bigger mesh-nodes + voice-wave logo, clean bottom nav, numbered settings groups, tidy segmented features.

## What you can do / how to use
- Local: nearby public people + frequency channels (100.00–999.99 MHz virtual channels over Bluetooth/Wi-Fi mesh). Private: one-to-one E2E people chats, Tor/onion for far contacts. Group: private groups, PIN channels, forums, invite links. Voice: PTT walkie-talkie, hands-free, replay. Settings: numbered groups above.
- Full-page chats, voice notes + transcript, online audio/video calls, large resumable files, offline map with live movement, QR contact save, SOS, Mesh Health Map, Compass, Scheduled Message, Reactions, Offline Translate BN-EN, Nearby Alert, Emergency Broadcast, Dark/Light Auto, Widget PTT/SOS.
- Relay is unlimited/infinity hops in Public, Private, Group and voice; private communication is end-to-end encrypted; saved contacts survive restart/update; old versions still connect (protocol unchanged).

## Honest status
Candidate awaiting phone confirmation: cold launch, launch update box, background notification, download resume, What's New, tab transitions, link speed, touch/nav in each style, two-phone mesh/onion/call, background swipe, iPhone and LoRa are untested on real hardware here. Same signing key — installs over 10.29.0, data kept.

---

# AetherMesh 10.30.0 — family mesh: Android • iOS • Windows • Linux • macOS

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
