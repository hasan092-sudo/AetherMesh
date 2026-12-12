# AetherMesh 10.28.0

Engineered by Shahriar Hasan. Offline walkie-talkie + Direct-ID messenger + tactical mesh. Opens straight to home (no intro), offline map, four styles (Origin Glass/Water, Liquid Glass, Only 3D, 3D+Glass), glass UI, per-style action effects, no floating overlay, no camera motion.

## Fixed in 10.28.0 (from Shahriar's phone video)
- Searching → Linked: root cause was online relay retry sleeping up to 40s+ while Tor was still connecting; now it polls every 700 ms and links within ~1s of Tor ready, with an honest "Searching (Tor connecting…)" state. No fake Linked.
- My name / My ID are filled immediately on open, never blank placeholders.
- No page-transition overlap/ghost at tab switches: all animations cancelled recursively, solid content background.
- PTT fully visible: smaller round button, clear bottom padding above the nav; toasts sit below the header and cover nothing (GPS toast included).
- Tidy, organized, premium management like the top mesh apps.

## New logo (10.27.0, kept)
- New logo everywhere, in the style of the best mesh apps (BitChat/Briar/Meshtastic): a simple strong symbol matching the app's work — connected mesh nodes with a voice wave. Applied to the launcher icon (adaptive foreground inside the safe zone, all densities, round icon), widget, wallpaper thumbnail, notification icon, in-app logo, and the Windows/Linux/Mac desktop icon. Header still has no logo beside the name — "AetherMesh" full and clean.

## Kept from 10.26.0
- Fast honest link status: "Running • Searching…" immediately, "Running • Linked" within a second of a real link. No fake Linked.
- No ghost/overlap in scroll or drawer; solid cards/sheets; tidy premium home; clean bottom nav (icon+label, subtle accent dot, no colored box).

## 17 features, tidy segmented in Chat tools (Safety / Mesh / Chat / Send & tools)
Mesh Health Map, Battery Saver Relay, Quick SOS, Voice transcript (honest unavailable), Channel Presets, Compass, Message Search, Pinned Messages, Scheduled Message, Reactions, Offline Translate BN-EN (basic dictionary, honest limits), Walkie Record Replay, Nearby Alert, Data/Battery Usage, Emergency Broadcast, File Resume, Dark/Light Auto + Widget PTT/SOS.

## What you can do / how to use
- Local / Private / Group / Voice / Settings bottom tabs. Nearby public people auto-show with Connect; private and private groups are invite-key only.
- Frequency tuner 100.00–999.99 MHz (virtual channels: same frequency = same channel over Bluetooth/Wi-Fi mesh), PTT walkie-talkie, full-page chats, voice notes, online audio/video calls and large files when internet is available, real Tor/onion private chat, offline map with live squad movement, QR contact save, SOS.
- Chat tools: open a chat, tap ＋, pick Safety / Mesh / Chat / Send & tools, tap the feature. Widget: add the AetherMesh widget, tap PTT or SOS.
- Relay is unlimited/infinity hops in Public, Private, Group and voice; private communication is end-to-end encrypted; saved contacts survive restart/update.

## Honest status
Candidate awaiting phone confirmation: cold launch, new logo on launcher/widget, link speed, scroll/drawer rendering, touch/nav in each style, two-phone mesh, compass/GPS, transcript, widget taps, iPhone and LoRa are untested on real hardware here. Same signing key — installs over 10.27.0, data kept, protocol unchanged (old versions still connect).

Download the latest APK or the Android-Windows-Linux-Mac package from Releases.
