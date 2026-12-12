# AetherMesh

Offline walkie-talkie + Direct-ID messenger + tactical mesh. Engineered by Shahriar Hasan.


**Update note:** signed with the same private release key as 10.16.0 — installs directly over it, no uninstall. Non-updated users still connect; protocol unchanged and backward compatible.

## What's new
- **Floating/roaming Falcon removed entirely:** no falcon flying over the UI, no overlay over other apps, no ghost falcon blocking header/search/content, no "display over other apps" permission. The falcon is now only a neat logo (launcher, small header, intro centre, widget, wallpaper).
- **Slow, smooth, premium intro (~2.8s, tap to skip):** black with calm emerald nebula edges, soft glow, falcon logo fades and gently scales in, one gentle ring, cream-gold "AetherMesh" name with a thin glowing line, tagline and "Engineered by Shahriar Hasan", then a smooth fade to home. No bottom navigation or any UI visible during the intro, no huge falcon, no particle mess.
- **Clean glass interior like the approved design:** dark glassmorphism — translucent teal glass cards, bright cyan rims, large rounded corners, rounded glass bottom navigation, readable text, nothing overlapping or blocking.
- **Four styles, each at its best:** Origin Glass/Water (fluid waves + glass), Liquid Glass (refraction, frost, inner glow), Only 3D (real depth, bevel, deep shadows, lift), and new 3D+Glass (3D depth + glass transparency together). **Flat style removed entirely** (saved Flat choices migrate to Liquid Glass; 3D+Flat Mixed migrates to 3D+Glass).
- **Action effects remain, in place, auto-switching with style:** TX/RX/relay/queued/delivered/typing/PTT voice-reactive/listening/incoming call/in-call/Tor/searching/NODE LINKED/SIGNAL LOST/SOS/file/error/success/stealth keep their honest colours and motion on the logo glow, rings, waveform and call/voice screens — glass refraction in glass styles, depth shadow/bevel in Only 3D, both combined in 3D+Glass, water wave in Origin. Nothing flies over or blocks the UI.
- **Anti-reverse-engineering:** private RSA-4096 release key, obfuscated own class/method names, encoded sensitive endpoints, mapping never published.

## What AetherMesh does
Offline walkie-talkie + Direct-ID messenger + tactical mesh. Unlimited relay hopping in Public/Private/Group/voice — intermediate phones carry messages further, so range is the living chain, not a fixed distance. Virtual frequency channels 100.00–999.99 MHz with favourites (same frequency = same channel; both sides need AetherMesh — it cannot tune FM radio or talk to shop walkie-talkie hardware), PIN channels, callsign/#-ID identity, squad roster, QR contact save (saved contacts survive restart/update), full-page chats with honest queued/sent/delivered/seen status, pro voice recording, PTT + hands-free lock, end-to-end encrypted private chat, real Tor with onion address for far online contacts, online audio/video calls, unlimited chunked/resumable file sending with no central server, offline map with consenting squad live movement, SOS, auto-delete, storage cap, stealth/decoy/PIN/panic wipe.

## How to use
- **Android:** install `AetherMesh-10.17.0.apk` (Android 8.0+). Pick Public/Private/Group, tune a frequency or add a person by Direct ID / QR, then chat, hold PTT to talk, or call. Choose your style in Settings: Origin Glass/Water, Liquid Glass, Only 3D, or 3D+Glass.
- **Windows:** unzip, double-click `run-aethermesh.bat` (Java 8+ required).
- **Linux / Mac:** unzip, run `./run-aethermesh.sh` (Java 8+ required; Mac 10.13+).
- **iPhone/iOS:** code included in the family; install needs TestFlight or AltStore (7-day refresh) — not in this package.

Engineered by Shahriar Hasan.

Phone test pending: clean premium intro with no nav visible, no floating/roaming falcon anywhere, glass home look, all four styles (Flat gone, 3D depth, 3D+Glass combined), action effects per style, touch/back/bottom menu, composer fit, 2–3 phone mesh, two-phone onion message, background swipe survival. iPhone build/test and LoRa untested.
