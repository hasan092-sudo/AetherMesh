# AetherMesh 10.21.0 — In-App Update Fixed (Storage Bug)

Offline walkie-talkie + Direct-ID messenger + tactical mesh. Engineered by Shahriar Hasan.

**Update note:** signed with the same private release key as 10.20.0 — installs directly over it, no uninstall. Non-updated users still connect; protocol unchanged and backward compatible.

## What's new
- **In-app Update fixed:** tapping Update no longer shows a storage error or kicks you out of the app. The update now downloads inside the app's own folder (no storage permission needed) with a progress bar, checks free space first and honestly tells you in Bangla + English how many MB are needed if space is truly low, verifies the downloaded file is a real newer AetherMesh before opening the installer, deletes old partial update files so storage never piles up, and on any failure you stay in the app with the real reason plus Retry and an Open-download-page fallback.
- **New professional AM logo:** a beautiful, stylish gold-and-teal **AM monogram** with gem nodes and mesh-network lines — used as the launcher icon (all densities + adaptive icon), in-app header logo, home widget, live wallpaper, notification icon, and Windows/Linux/Mac desktop icon. Readable at small sizes.
- **Intro sequence (about 7 seconds, slow, smooth, premium, tap to skip):** phones/nodes turn **ON one by one** (active), then **connect to each other forming a net/web** (mesh), and **from that net the AM writing/logo forms**, then the **AetherMesh name** (only the writing — mesh-node letters, signal hopping through them) with "Engineered by Shahriar Hasan", then a smooth fade to home. **No falcon/bird anywhere in the intro, no camera motion, no navigation/UI visible during the intro, nothing overlapping.**
- **Floating/roaming overlay removed (kept):** nothing flies over the UI or other apps, no "display over other apps" permission.
- **Clean glass interior:** dark glassmorphism — translucent teal glass cards, bright cyan rims, large rounded corners, rounded glass bottom navigation, readable text.
- **Four styles, each at its best:** Origin Glass/Water (fluid waves + glass), Liquid Glass (refraction, frost, inner glow), Only 3D (static real depth, bevel, deep shadows, lift — no camera tilt), and 3D+Glass (3D depth + glass transparency together). Flat style removed (saved Flat migrates to Liquid Glass; 3D+Flat Mixed migrates to 3D+Glass).
- **Action effects remain, in place, auto-switching with style:** TX/RX/relay/queued/delivered/typing/PTT voice-reactive/listening/incoming call/in-call/Tor/searching/NODE LINKED/SIGNAL LOST/SOS/file/error/success/stealth keep honest colours and motion on the AM logo glow, rings, waveform and call/voice screens — glass refraction in glass styles, depth shadow/bevel in Only 3D, both in 3D+Glass, water wave in Origin.
- **Anti-reverse-engineering:** private RSA-4096 release key, obfuscated own class/method names, encoded sensitive endpoints, mapping never published.

## What AetherMesh does
Offline walkie-talkie + Direct-ID messenger + tactical mesh. Unlimited relay hopping in Public/Private/Group/voice — intermediate phones carry messages further, so range is the living chain, not a fixed distance. Virtual frequency channels 100.00–999.99 MHz with favourites (same frequency = same channel; both sides need AetherMesh — it cannot tune FM radio or talk to shop walkie-talkie hardware), PIN channels, callsign/#-ID identity, squad roster, QR contact save (saved contacts survive restart/update), full-page chats with honest queued/sent/delivered/seen status, pro voice recording, PTT + hands-free lock, end-to-end encrypted private chat, real Tor with onion address for far online contacts, online audio/video calls, unlimited chunked/resumable file sending with no central server, offline map with consenting squad live movement, SOS, auto-delete, storage cap, stealth/decoy/PIN/panic wipe.

## How to use
- **Android:** install `AetherMesh-10.21.0.apk` (Android 8.0+). Pick Public/Private/Group, tune a frequency or add a person by Direct ID / QR, then chat, hold PTT to talk, or call. Choose your style in Settings: Origin Glass/Water, Liquid Glass, Only 3D, or 3D+Glass.
- **Windows:** unzip, double-click `run-aethermesh.bat` (Java 8+ required).
- **Linux / Mac:** unzip, run `./run-aethermesh.sh` (Java 8+ required; Mac 10.13+).
- **iPhone/iOS:** code included in the family; install needs TestFlight or AltStore (7-day refresh) — not in this package.

Engineered by Shahriar Hasan.

Phone test pending: in-app Update tap downloads with progress and installs over 10.20.0 without storage error or leaving the app; 7-second nodes-on → net → AM → AetherMesh-name intro (no bird, no nav, no camera motion), new AM logo on launcher/header/widget/wallpaper/notifications, static 3D depth, glass home look, all four styles, action effects per style, touch/back/bottom menu, composer fit, 2–3 phone mesh, two-phone onion message, background swipe survival. iPhone build/test and LoRa untested.
