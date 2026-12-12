# AetherMesh — Offline Mesh Walkie-Talkie & Messenger

Engineered by Shahriar Hasan.

## What was wrong (found, not guessed)
10.21.0 added the in-app update file provider, but the R8 obfuscation keep-list was never updated for it (or EdgeGlowService). R8 renamed/removed those classes, so Android could not instantiate the manifest provider `UpdateFileProvider` — providers start before the first screen, so the app died on a black splash and returned home on every launch, before any in-app guard could run. Verified in the shipped 10.22.0 dex: `UpdateFileProvider` absent, `EdgeGlowService` renamed.

## Fixed in 10.23.0
- R8 keep rules for `UpdateFileProvider` and `EdgeGlowService` (+ ContentProvider members).
- Build gate: the build now fails unless every manifest component class exists by name in the dex.
- Minimal launch: home appears first; permissions, mesh service and invite handling are deferred until after the first frame. Intro animation removed (straight to home) per owner priority — all in-app style/effect animations remain.
- New creative tower+mesh logo everywhere (launcher safe-zone, in-app, widget, desktop).
- Offline Map is now also in the main ☰ menu (plus chat ＋ → Map): pan/zoom, pins, search, live location/movement, tiles cached for offline use.

## Features (unchanged)
Offline walkie-talkie (PTT + hands-free), private/group/public mesh messaging with unlimited relay hops, end-to-end encrypted private chat, nearby discovery + Connect, QR friend add with Save, photo/file/voice (online large files chunked/resumable, no size limit), online audio/video calls, Tor onion private chat, offline map with live movement, four visual styles (Origin Glass/Water, Liquid Glass, Only 3D, 3D+Glass), PIN lock, Decoy, Stealth, Panic Wipe, in-app update.

## How to use
- Android: install the APK over the old version (same signing key, data preserved). Open the app — it goes straight to Home. Add people via Nearby/QR, then message or hold PTT in Voice.
- Windows: unzip the package, double-click `run-aethermesh.bat` (Java required).
- Linux/macOS: unzip, run `./run-aethermesh.sh` (Java required).
- Offline Map: ☰ menu → Offline Map, or inside a chat ＋ → Map.

## Honest status
Full test suite ALL PASS, dex manifest-component gate ALL PRESENT, signed v2+v3 with the same private release key (installs over 10.22.0). Phone confirmation still needed: install 10.23.0 and confirm the app opens to Home. Two-phone mesh/onion/call, background swipe, iPhone and LoRa tests remain pending.

Download: https://github.com/hasan092-sudo/AetherMesh/releases/tag/v10.23.0
