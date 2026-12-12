# AetherMesh 10.15.0 — Portal Ring Falcon

**IMPORTANT — signing key change:** this build is signed with the new private release key. Uninstall the old AetherMesh first (back up contacts in-app first), then install 10.15.0. Users who have not updated can still connect with 10.15.0 — the mesh/chat/voice/Tor protocol is unchanged and backward compatible.

## What's new
- **Portal Ring intro:** black screen, ghost Falcon emerges with mist trail, flies fast circles around the centre logo drawing a glowing portal ring, dives through it — logo blooms, eye flares, ring shatters into particles, name appears, ghost Falcon flies up to the header and roams free. ~1.9s, tap to skip, never delays use.
- **Logo glows all the time:** strong emerald-cyan bloom halo, thick pulsing rings, twinkling mesh nodes, bright sweep, eye flare; the Falcon inside the logo is alive (breathing, look-around eye, feather shimmer). Bigger header logo (54dp).
- **Roaming full-body flying Falcon** (not the square icon): wanders the app on smooth flight paths with banking, wing flap and glowing trail; occasionally swoops to the logo — touch burst with shockwave rings, sparkles, spring reaction and haptic; merges/rest and ghost-emerges. Tap the logo and it swoops to it.
- **Floating Falcon over other apps actually appears:** first-run onboarding card explains it and takes you to Android's "display over other apps" permission in one tap; after granting, it auto-starts on resume/boot, roams the screen, drag to move (edge-snap), tap opens AetherMesh, long-press hides. Settings shows honest status (ON / permission missing / OFF). Live wallpaper, widget and edge glow in Settings → Falcon screen effects.
- **Falcon effect per action (honest states):** idle slow orbit+soft glow; typing attentive twinkle; sending/TX red-orange flare+fast orbit; receiving/RX green pulse; relay cyan speed-up+rings; queued amber slow blink; delivered emerald flare; PTT voice-reactive rings; listening soft rings; incoming call urgent pulse; in-call breathing glow; Tor connecting purple spin / connected purple-cyan; searching radar sweep; NODE LINKED green, SIGNAL LOST grey-red; SOS red strobe; file progress ring; error red; success gold sparkle; stealth/decoy dim. Online = cyan/blue, offline mesh = emerald.
- **One Falcon design language everywhere:** black-chrome + emerald-cyan glow, mesh-node motifs across splash, header, chat, composer, PTT, settings, map, empty states, dialogs, widget, wallpaper and floating Falcon; five whole-app styles (Origin Glass/Water, Liquid Glass, Only 3D, Samsung Flat, 3D+Flat Mixed).
- **Anti-reverse-engineering hardened:** private release signing key (RSA 4096), own class/method names obfuscated (only Android framework callback names remain readable in a JADX re-test), sensitive endpoints encoded, no debug info, mapping file never published.

## What AetherMesh does / how to use
Offline walkie-talkie + Direct-ID messenger + tactical mesh: unlimited relay hopping in Public/Private/Group/voice (intermediate phones carry messages further), virtual frequency channels 100.00–999.99 MHz with favourites, PIN channels, Direct callsign/#-ID, squad roster, QR contact save, full-page chats, pro voice recording, PTT + hands-free lock, end-to-end encrypted private chat, real Tor with onion address for far online contacts, online audio/video calls and unlimited chunked file sending, offline map, SOS, auto-delete, storage cap, stealth/decoy/panic wipe. Pick a style in Settings; enable Falcon screen effects there; same frequency = same channel, both sides need AetherMesh. Engineered by Shahriar Hasan.

Phone test pending: launcher icon, Portal Ring intro, constant glow, roaming/merge/ghost, floating Falcon after permission, every style touch/back, 2–3 phone mesh, onion message, background swipe.

---

# Previous release notes (10.14.0)

**Engineered by Shahriar Hasan**

AetherMesh is a real offline walkie-talkie, Direct-ID messenger and tactical mesh app. Phones relay for each other over Bluetooth LE and Wi-Fi Direct/LAN with **unlimited/infinity hops** in Public, Private, Group, Private Group and voice — messages travel phone-to-phone-to-phone as far as the chain of devices reaches. Online, it bridges through Tor (real onion identity) and Nostr relays. Nothing is fake or simulated: status is honest (queued is not delivered, real last-seen/heartbeat only).

## What's new in 10.14.0

- **Final logo: Chrome Falcon** (3D black-chrome falcon, glowing cyan eye, emerald-cyan mesh feathers). The old hexagon logo is gone everywhere: Android launcher + adaptive icon, splash, in-app header/empty states, Windows `.ico`, Linux hicolor icons, desktop and Apple icon assets.
- **International-style splash animation** (~1.2 s, tap to skip, never delays use): node ignites → mesh lines draw the Falcon → eye glow → light sweep → signal rings → "AetherMesh / Engineered by Shahriar Hasan" → logo flies toward the header. Samsung Flat style gets a short, calm splash.
- **Alive in-app logo**: gentle glow pulse, mesh-node twinkle, light sweep, touch press/spring, and real TX (red) / RX (green) / RELAY (cyan) ring reactions from live mesh activity. Calms automatically below 20% battery and stays static in Samsung Flat.
- **All-time Falcon screen effects** (Settings → Falcon screen effects, all toggleable, battery-aware):
  - *Floating Falcon bubble* over other apps (needs "display over other apps" permission): tap opens AetherMesh, drag moves it, long-press hides it; ring shows real TX/RX/RELAY state.
  - *Animated Falcon live wallpaper* for home/lock screen with signal rings and node twinkle; calms below 20% battery.
  - *Home-screen widget* "AetherMesh Falcon" with honest link status (NODE LINKED / SIGNAL LOST); tap opens the app. Add it via long-press home screen → Widgets.
  - *Edge glow* on incoming messages (needs overlay permission), on by default, calm in low power.
  - Honest OS limit: launcher icons cannot animate continuously on Android/iOS — the launcher Falcon is a sharp static icon; the animation lives in the splash, app, bubble, wallpaper and widget.
- **Anti-reverse-engineering, strengthened and verified in the built APK**: R8 full shrinking + obfuscation with dictionary renaming and class repackaging (verified: dex classes are `A1`, `B0`, `C2`…; original class names such as `Logic` do not appear), no SourceFile/LineNumber/LocalVariable debug info, `debuggable=false` in the manifest, log stripping, encoded sensitive strings (relay/update endpoints), encrypted text assets, signature-certificate verification against Shahriar's known key with an honest "unknown signing key / may be tampered" warning, debugger + Frida/instrumentation marker scan, root (su) and test-keys warnings (warnings inform, they never fake-block the owner), cleartext traffic disabled (system trust anchors only), no secrets/keys/tokens in source or APK (verified by string scan). Honest limit: obfuscation makes reverse engineering hard, not impossible. Custom native-code logic is not in this build (no NDK in the build environment; Tor already runs as native libraries).
- Everything from 10.13.0 stays: bottom-menu/touch/back fixes in every style, QR friend save, online audio/video calling, unlimited-size chunked/resumable online file sending, Tor onion messaging.

## All features

- **Mesh relay, unlimited hops**: Public, Private, Group and Private Group traffic and voice all relay phone-to-phone with chunk deduplication (loops/storms prevented), smart routing and dead-drop store-and-forward. Range grows with every intermediate device; there is no artificial hop limit.
- **Walkie-talkie voice**: push-to-talk with hands-free lock, TX/RX/RELAY indicators, speaker/earpiece/Bluetooth output switching, Auto-Play or Tap-to-Play queue, pro voice recording (waveform, hold-to-record, slide-to-cancel, replay buffer).
- **Frequency tuner**: virtual channels 100.00–999.99 MHz in 0.01 steps with favorite channels. Same frequency = same in-app channel for voice/message/relay over the Bluetooth/Wi-Fi mesh; different frequency = separate channel. It does not receive FM radio and does not talk to hardware walkie-talkies — both sides need AetherMesh.
- **Private PIN channels, Direct callsign/ID targeting, squad roster** with per-member alert tones, mute, range-entry alerts and live `NODE LINKED / SIGNAL LOST`.
- **Identity & discovery**: Public / Private / Group segmented; name entered once at first open (no profile edit); automatic `#`-ID (never user-entered, no demo name/address prefilled); nearby public people auto-show with Connect; private and private groups are invite-key only and invisible to uninvited people; private-group invite link; QR friend info — scan shows info + Save, tap Save and the contact is kept permanently.
- **Encryption & Tor**: end-to-end encryption for private communication (relay nodes cannot read private payloads), real Tor with onion identity and add-by-onion-address. Private/Tor is one conversation: nearby offline without an onion address, far online via onion/Tor (onion address needed).
- **Chat**: full-page conversations, Messenger-like chat list and bottom chat options, composer never covered, timestamps/date dividers, signal/hop badge per message and voice note.
- **Online calls & files**: audio/video calling with accept/decline, mute, speaker, camera switch and no false "connected" state; file sending with no artificial size limit, chunked and resumable with progress, no central server storing files.
- **Auto-delete**: 1/6/12/24/48 hours plus custom, with a top banner showing the rule. Saved contacts/info survive restart and update; only manual delete or panic wipe removes them — auto-delete/storage cleanup never deletes saved contacts.
- **Storage**: 100 MB default local cap (customizable), warning at 85–90%, oldest data deleted first at cap, manual clear and panic wipe.
- **Battery**: below 20% the app self-preserves — close/direct signals remain, heavy relay and effects calm down; zero-loop idle.
- **Safety**: stealth quick-mute, Decoy, PIN lock, panic wipe. All settings ON by default except safety settings (stealth/decoy/PIN/live location).
- **Offline map**: GPS pin, search, live movement of consenting squad members (Map under the chat ＋ button).
- **Background**: real heartbeat/background notification designed to survive Recents swipe on Android; iOS background limits apply honestly.
- **Five fully separate styles** transforming the whole app: Origin Glass/Water (bottom-nav drag/swipe only here), Liquid Glass, Only 3D, Samsung Flat, 3D+Flat Mixed. Only the selected style's effects run; no always-on bubble; touch/back/bottom-menu work in every style; settings reachable from every screen; auto-fit on all phone screens; effects scale down on low-end phones, features are never removed.
- **Updates**: online update check plus offline notice from a newer nearby version; tapping Update performs it in-app; new versions work with the old app.
- **Cross-platform family**: Android (8.0+), Windows 10/11 and modern Linux (desktop jar + runners, no compiling), Mac (10.13+), iOS 15+ source (iPhone install needs TestFlight or AltStore 7-day refresh; iPhone build/testing not done yet).

## How to use

- **Android**: download `AetherMesh-10.14.0.apk`, open it, allow install from your browser/files app if asked, then open AetherMesh and enter your name once. Grant Bluetooth/location/notification permissions so the mesh can find nearby phones.
- **Windows**: download the combined zip, unzip, double-click `run-aethermesh.bat` (Java 17+ required).
- **Linux/Mac**: unzip, run `./run-aethermesh.sh` (Java 17+ required).
- **Talk**: pick a frequency or channel, hold PTT to talk, release to listen; tap the lock for hands-free. Same frequency/channel on both phones = same conversation.
- **Add a friend**: show/scan the QR code, tap Save; or share your invite key/onion address for private chat. Private groups join by invite link/key only.
- **Falcon effects**: Settings → Falcon screen effects → turn on the floating bubble (allow "display over other apps"), set the live wallpaper, toggle edge glow; add the widget from your home screen's Widgets list.
- **Styles**: Settings → style picker; the whole app changes. Bottom-nav drag works only in Origin Glass/Water, by design.

## Honest status

- Unit test suite (including new ChromeFalcon114 tests) passes; APK builds, signs (v2+v3) and verifies; icon resources, services, wallpaper and widget declarations verified in the APK; obfuscation verified in the dex.
- **Phone test pending**: launcher icon appearance, splash, bottom menu/touch/back in every style, bubble/wallpaper/widget/edge-glow on a real phone, background Recents swipe, 2–3 phone mesh relay and two-phone onion message still need Shahriar's phone(s). Not claimed as phone-proven.
- LoRa untested. iPhone build/testing not done. Emulator testing is not possible in the build environment.
