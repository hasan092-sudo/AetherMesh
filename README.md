# AetherMesh

# AetherMesh 10.26.0

Engineered by Shahriar Hasan. Opens straight to home (no intro), simple clean final logo, offline map, four styles (Origin Glass/Water, Liquid Glass, Only 3D, 3D+Glass), glass UI, per-style action effects, no floating overlay, no camera motion.

## Fixed in 10.26.0 (from Shahriar's phone video)
- Fast honest link status: header shows "Running • Searching…" immediately and flips to "Running • Linked" within a second of a real link (700 ms status tick; online transport starts before Tor bootstrap so it never delays linking). No fake Linked.
- No ghost/overlap: cards and drawer/sheets are now solid (near-opaque), the scrolling page has a solid background and proper clipping, and UI rebuilds are coalesced and deferred while you scroll — text/cards no longer double-draw or overlap.
- Tidy premium home (BitChat/Briar/Messenger management): clear hierarchy, segmented sections, no wasted space, empty Nearby now explains itself, banner sits in a card, avatar initials clean.
- Header: no logo beside the name — "AetherMesh" full and clean.
- Bottom nav redesigned: no big colored box over the selected menu; clean icon+label bar with a subtle accent dot + accent label for the selected tab.

## 17 features, tidy segmented in Chat tools (Safety / Mesh / Chat / Send & tools)
Mesh Health Map, Battery Saver Relay, Quick SOS, Voice transcript (honest unavailable), Channel Presets, Compass, Message Search, Pinned Messages, Scheduled Message, Reactions, Offline Translate BN-EN (basic dictionary, honest limits), Walkie Record Replay, Nearby Alert, Data/Battery Usage, Emergency Broadcast, File Resume, Dark/Light Auto + Widget PTT/SOS.

## How to use
Open a chat, tap ＋ Chat tools, pick a section, tap the feature. Widget: add the AetherMesh widget, tap PTT or SOS. Bottom tabs: Local / Private / Group / Voice / Settings.

## Honest status
Candidate awaiting phone confirmation: cold launch, link speed, scroll/drawer rendering, touch/nav in each style, two-phone mesh, compass/GPS, transcript, widget taps, iPhone and LoRa are untested on real hardware here. Same signing key — installs over 10.25.0, data kept, protocol unchanged (old versions still connect).

Download the latest APK or the Android-Windows-Linux-Mac package from Releases.
