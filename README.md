# AetherMesh 10.16.0 — One Falcon Everywhere

**Update note:** 10.16.0 is signed with the same private release key as 10.15.0, so it installs directly over 10.15.0 — no uninstall needed. Users who have not updated can still connect: the mesh/chat/voice/Tor protocol is unchanged and backward compatible.

## What's new
- **One Falcon identity everywhere:** the same free Falcon — no square box, no round frame, no mismatched birds — is now the launcher/adaptive/round icon, the Portal Ring intro centre, the glowing header logo, the roaming Falcon, the floating Falcon over other apps, the widget, the live wallpaper, the notification icon, and the Windows/Linux/Mac desktop icons. The in-app logo asset and flying-Falcon asset are literally the same file.
- **Portal Ring intro every launch:** cold start, warm launcher tap, and return after background/swipe all show the intro — ghost Falcon emerges, circles the centre Falcon drawing a glowing portal ring, dives through, ring shatters into particles, name appears, ghost Falcon flies to the header and roams free. Tap to skip, never delays use.
- **Bigger, clearly visible Falcon:** roaming Falcon doubled in size with strong emerald-cyan bloom (no more tiny faint blur), floating Falcon enlarged, header logo bigger with constant strong glow.
- **Natural flight:** wing-flap bursts and glides, banking into turns, curved wander paths, speed easing — a real bird, not a sliding icon.
- **Creative Falcon design on every screen:** emerald-to-cyan gradient buttons, dark chrome-teal gradient cards with glowing edges, gradient navigation/composer/PTT — Voice, Group, Public/Private, chat, composer, call, squad, map, QR, settings, About, empty states, dialogs, onboarding, PIN/decoy. Five whole-app styles preserved (Origin Glass/Water, Liquid Glass, Only 3D, Samsung Flat, 3D+Flat Mixed).
- **Nothing clipped:** PTT fully above the bottom navigation, "Talking to" and all text fully visible, composer/nav never cover content.
- **Falcon effect per action (honest states):** idle, typing, TX red-orange, RX green, relay cyan, queued amber, delivered emerald, PTT voice-reactive, listening, incoming call, in-call, Tor purple/purple-cyan, searching, NODE LINKED green, SIGNAL LOST grey-red, SOS strobe, file, error, success gold, stealth dim. Online = cyan/blue, offline mesh = emerald.
- **Anti-reverse-engineering:** private RSA-4096 release key, obfuscated own class/method names, encoded sensitive endpoints, mapping never published.

## What AetherMesh does
Offline walkie-talkie + Direct-ID messenger + tactical mesh. Unlimited relay hopping in Public/Private/Group/voice — intermediate phones carry messages further, so range is the living chain, not a fixed distance. Virtual frequency channels 100.00–999.99 MHz with favourites (same frequency = same channel; both sides need AetherMesh — it cannot tune FM radio or talk to shop walkie-talkie hardware), PIN channels, callsign/#-ID identity, squad roster, QR contact save (saved contacts survive restart/update), full-page chats with honest queued/sent/delivered/seen status, pro voice recording, PTT + hands-free lock, end-to-end encrypted private chat, real Tor with onion address for far online contacts, online audio/video calls, unlimited chunked/resumable file sending with no central server, offline map with consenting squad live movement, SOS, auto-delete, storage cap, stealth/decoy/PIN/panic wipe.

## How to use
- **Android:** install `AetherMesh-10.16.0.apk` (Android 8.0+). Pick Public/Private/Group, tune a frequency or add a person by Direct ID / QR, then chat, hold PTT to talk, or call. Enable the floating Falcon from the first-run card or Settings → Falcon screen effects (needs "display over other apps" permission).
- **Windows:** unzip, double-click `run-aethermesh.bat` (Java 8+ required).
- **Linux / Mac:** unzip, run `./run-aethermesh.sh` (Java 8+ required; Mac 10.13+).
- **iPhone/iOS:** code included in the family; install needs TestFlight or AltStore (7-day refresh) — not in this package.

Engineered by Shahriar Hasan.

Phone test pending: launcher icon, Portal Ring intro on every launch, constant glow, roaming/floating Falcon visibility and natural flight, every style touch/back/bottom menu, composer fit, 2–3 phone mesh, two-phone onion message, background swipe survival. iPhone build/test and LoRa untested.

---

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
