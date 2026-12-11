# AetherMesh 10.12.0

**Engineered by Shahriar Hasan**

AetherMesh is an offline-first mesh messenger and walkie-talkie. Phones talk
directly to each other over Bluetooth LE, Wi-Fi Direct / Wi-Fi Aware, and the
local network (LAN), and relay each other's encrypted packets hop by hop, so a
message can travel far beyond the range of a single phone. When internet is
available, an online path (Nostr relays, optionally through Tor) and an
automatic online-to-offline bridge connect distant and offline users into the
same mesh. No account, no phone number, and no central server holding your
messages: conversations live only on the participants' own devices.

This document is the full English README and the 10.12.0 release notes. It
lists every feature, what you can do with the app, how to use each feature
step by step, what is new in this update, and the honest limits.

---

## What's new in 10.12.0

Phone report: selecting **Samsung Flat** froze the whole app —
touch stopped, even Back did not work, and the screen recorded
black. Fixed, plus three new systems:

- **Samsung Flat freeze / black screen fixed.** Contributors
  fixed together: (1) screenshot protection was ON by default,
  so Android `FLAG_SECURE` blacked the whole main window in
  screen recordings and demos (dialog sheets are separate
  windows, so only they showed over black) — it is now OFF by
  default, ON only while PIN-locked or if you turn it on
  yourself in Settings; (2) dialog/root window-insets
  listeners set padding unconditionally with unconsumed
  insets, a padding→layout→insets loop that can block the
  main thread — padding now changes only when the inset
  actually changes and insets are consumed; (3) a style
  switch rebuilt the whole UI synchronously inside the sheet
  tap, before the sheet window was gone — rebuild now runs
  on the next frame, is re-entrancy-guarded, and any failure
  falls back to a visible UI instead of a frozen/black app;
  (4) wallpaper/scrim/effect/boot layers can never consume
  touches, and the boot overlay is removed fast with a
  failsafe so the main UI always appears. Touch, in-app
  back and Android Back work in every style.
- **Friend QR save.** My QR now carries name, #-ID, node ID,
  public key and onion address (if any) with a checksum —
  never any private key. Another person taps **Private →
  Scan friend QR**, scans it, and sees the friend's info
  with fingerprint and a **Save friend** button. Saving is
  permanent (never auto-deleted) and opens the chat.
  Tampered/fake QR is refused; scanning an already-saved
  friend shows "already saved" with Open chat.
- **Online file/video/voice with NO size limit.** Sending a
  file, video or voice clip in a private chat has no
  artificial cap online — even **19 GB in one go** is
  allowed. It streams in 32 KB end-to-end-encrypted chunks
  (never the whole file in memory, no central server stores
  it), with progress %, speed, pause/resume and cancel.
  Resume state is kept, so after a disconnect or app
  restart, sending the same file to the same friend
  continues where it stopped. The receiver sees the size in
  **Private → Transfers** and taps Accept/Reject; if the
  phone lacks free space it refuses honestly with the
  numbers. Every chunk and the whole file are hash-checked;
  "received" is shown only after the whole-file hash
  verifies. Honest limits: speed depends on both nets;
  the Tor path is slower; a fully offline friend receives
  it when a path (online/bridge/mesh) next exists.
- **Online audio + video calls.** In a private chat, tap
  📞 for audio or 🎥 for video. States are honest:
  calling → ringing (only when the friend's phone rings)
  → connected (only when they accept); declined, busy,
  missed and not-reachable are shown as they are — never a
  fake "connected". Incoming calls show Accept/Reject;
  missed calls leave an entry in the chat. In call: mute,
  speaker/earpiece, video on/off, switch camera, duration,
  end call. Signaling and media ride the same
  end-to-end-encrypted private path (online relay / Tor
  onion / LAN / mesh); relays carry ciphertext only.
  Mic/camera permission is asked gracefully. If the friend
  is offline or has no net, you get an honest
  "not reachable" and can send a voice message instead.
  Video is real camera frames at an honest low frame rate
  suited to mesh/relay paths.

---

## What you can do with AetherMesh

- Message nearby people with **no internet and no mobile network**, directly
  phone to phone.
- Reach people far away through a chain of relay phones — unlimited hops,
  in private chats, groups and public channels alike.
- Use it as a **walkie-talkie**: hold to talk on a frequency channel, or send
  voice messages with a professional recorder.
- Chat privately with end-to-end encryption; relay phones carry sealed
  packets they cannot read.
- Create private groups that only invited people can see or join.
- Send photos, files, stickers, reactions, polls and location pins.
- Bridge online and offline: a message sent online is delivered to an
  offline phone when any nearby phone with internet bridges it into the
  mesh, automatically.
- Route the online path through **Tor** and publish a Tor onion identity
  address so people can reach you without knowing who you are.
- Use an **offline map** with pins, saved places, search and opt-in live
  location sharing over the mesh.
- Keep working in the background: the mesh keeps relaying after you swipe
  the app away from Recents.
- Protect yourself with a PIN lock, Stealth mode, Decoy mode and Panic Wipe.
- Update inside the app when a new version is published, and be notified
  about updates even offline through the mesh.

---

## How to use each feature, step by step

### First open: your name and #ID
1. Open AetherMesh. The name field is empty — there is no demo name.
2. Type your own name once and confirm. It cannot be edited later, so
   choose carefully.
3. Your **#ID** (for example #250) is generated automatically and is unique
   to your install. You never type it.
4. Allow Bluetooth, Wi-Fi, location (needed by Android for Bluetooth
   scanning), microphone and notification permissions when asked.

### Nearby people and Connect (Local / Public)
1. Open the **Local** tab. Nearby public AetherMesh users appear
   automatically with signal strength and hop count.
2. Tap **Talk** to speak on the public channel, or **Connect** beside a
   person to open a private end-to-end encrypted chat with them.
3. If nobody is near, the list honestly says so. Messages you send are
   queued and relayed when a path appears.

### Private chat
1. Open the **Private** tab, or tap Connect beside a nearby person, or add
   a saved contact by name + ID / QR code.
2. Type in the Messenger-style bottom bar: **+** for tools, camera for a
   photo, gallery for images/files, microphone for voice, emoji inside the
   text field, like button that becomes Send while typing.
3. A message shows **Queued** until a real receipt arrives; delivered and
   seen ticks come only from real receipts. The hop count under a message
   shows how many relay phones it crossed.
4. Private packets are end-to-end encrypted and relay unlimited hops;
   relay phones cannot read them.

### Voice messages (professional recorder)
1. Press and hold the microphone: a live waveform and red timer show while
   you record.
2. Slide left to cancel, slide up or tap to lock hands-free, release to
   send.
3. With the eye/preview option you can listen before sending, then Send or
   delete.
4. Voice bubbles show waveform and duration; tap to play/pause, and use
   1x / 1.5x / 2x speed.

### Walkie-talkie (Voice tab)
1. Open the **Voice** tab and tune the frequency dial (or pick a saved
   favourite). Everyone on the same frequency hears you.
2. Hold the big **PTT** button to talk; release to listen. A hands-free
   lock is available for long transmissions.
3. PIN channels: enter a PIN to join a private voice channel; only people
   with the same PIN can hear.
4. Voice packets relay through nearby phones like messages, unlimited hops.

### Groups (private, invite-only)
1. Open the **Group** tab and create a private group.
2. Tap **Invite link** to share it: Android share sheet, Copy link, or QR
   code. The link carries the real group key, expires in 7 days, and is
   refused if tampered with or expired.
3. The invited person taps the link (or pastes it / scans the QR), confirms,
   and joins. People who were not invited cannot see the group at all.
4. Group chat works like private chat: text, voice, photo, file, reactions,
   polls, pins — all encrypted, all relayed unlimited hops.

### Online chat and the online/offline bridge
1. Everything is ON by default: Settings → Online path, Bridge and Mailbox
   are already enabled. You do not need to change anything.
2. When both phones have internet, messages go directly online — no middle
   phone is needed, however far apart you are.
3. When the receiver has no internet, the message waits and is bridged in
   automatically as soon as any nearby phone with internet appears. The
   bridge phone cannot read private contents.
4. When you have no internet but someone nearby does, you still receive
   online messages through that bridge.

### Tor and Tor identity
1. Open **Settings -> Tor** (gear icon works from every screen).
2. Keep internet on and watch the percentage. You are connected
   only when the headline shows **Connected - 100%** with a full
   progress bar. "Connecting - N%" means not connected yet; online
   traffic waits (fail-closed, never leaks direct).
3. If it shows "Tor could not connect", the real reason is printed
   on the page, auto-retry runs with backoff, and **Retry Tor**
   tries again immediately.
4. Your onion address appears on that page. It is shareable
   (Copy / Share / My onion QR) only at Connected 100%; before
   that it is marked "not live yet".
5. To message someone by onion address: **Private -> Add by
   onion address**, paste/scan their address, Save & open chat.
   See "Add by onion address" in What's new above.
6. Stealth/Decoy silence Tor completely.

### Offline map and live location
1. Inside a chat, tap **+ → Map**.
2. Pan and pinch-zoom; your GPS position, compass, pins (you, contacts,
   SOS, shared, saved places), distance/bearing and route line are shown.
3. Long-press to drop a pin, search by coordinates or saved place, and
   share a pin over the mesh.
4. Turn on live location sharing to let chosen people see you move over the
   mesh; stop it any time. Sharing is opt-in and off by default.
5. Map tiles download once while online, then work fully offline
   (© OpenStreetMap contributors). A tactical grid shows where no tiles are
   cached yet.

### Background running (survives Recents swipe)
1. The ongoing notification is real: it shows live links, relayed count and
   uptime from a heartbeat, and disappears if the service truly dies.
2. Swipe AetherMesh away in Recents — the notification must stay and its
   counters keep changing. That is your proof it is running.
3. Tap **Stop** on the notification to stop it; reopen the app to restart.
4. On Vivo/iQOO, Xiaomi, Samsung, Oppo/Realme/OnePlus, open
   **Settings → Background running** and follow the exact autostart /
   battery steps for your brand, or the phone may kill the service.
   Force Stop always stops everything until you reopen the app.

### Styles and appearance
1. Open **Settings → UI style** and pick one of the five styles listed
   above. Only that style's effect, shape, depth and animation run —
   everywhere, with no mixing.
2. Glass/3D intensity sliders, colour themes, custom RGB accent and
   wallpapers are in the same place. A style-named wallpaper applies only
   inside its own style.
3. The layout auto-fits small and large phones.

### Security: PIN, Stealth, Decoy, Panic Wipe
1. **Settings → Security & lock**: set a PIN. The app then asks for it on
   open; wrong attempts are rate-limited.
2. **Stealth** hides presence and stops online/Tor activity.
3. **Decoy**: a separate PIN opens a harmless-looking app with none of your
   real contacts, groups or settings visible and nothing sendable. It
   protects you if someone forces you to unlock the phone.
4. **Panic Wipe** permanently erases identity, contacts, groups, messages,
   drafts and keys from the phone. Saved contacts are never auto-deleted
   by anything else — only your manual delete or Panic Wipe removes them.

### Battery behaviour
- Below 20% charge your phone sends sparse, low-rate signals to save power
  and relays only through nearby strong-signal phones; higher-charge phones
  scan continuously and catch those signals over Bluetooth or Wi-Fi.
- Each relay phone re-transmits freshly, so signal strength resets every
  hop, using adaptive minimum reliable transmit power. Message data stays
  byte-identical through relay; only hop metadata changes.
- Phones auto-connect and auto-reconnect when they come back in range.

### Updates
1. **Settings → Check for update** asks GitHub for the latest release (only
   when you tap; never on launch, never in Decoy/Stealth) and offers
   Download & install inside the app. Your name, #ID, contacts, groups,
   messages and settings stay intact.
2. Offline, a newer nearby version announces itself over the mesh
   ("New update available") without downloading anything.
3. New versions keep working with old versions on the mesh.

### Backup, QR and search
- **My QR** shares your identity for adding; scan a QR to add a person or
  join a group.
- **Backup / Restore** exports an encrypted backup of identity, contacts
  and groups; restore it on a new phone with your password.
- **Search** finds people by name or #ID and messages by text.

### Desktop and Apple
- The Desktop zip runs on Windows 10/11, modern Linux and macOS 10.13+
  (Java required) and joins the same mesh family.
- The Apple zip is iOS 15+ source. Installing on iPhone needs TestFlight
  (Apple Developer account) or AltStore with a 7-day refresh; it is not
  compiled or phone-tested yet.

---


### Save a friend by QR (10.12.0)
1. Friend opens **Private → My QR** (or profile My QR).
2. You tap **Private → Scan friend QR** and point the camera.
3. Their name, #-ID, onion (if any) and key fingerprint appear
   with a **Save friend** button. Tap it — saved permanently,
   chat opens. Fake/tampered QR is refused.

### Send a huge file/video/voice online (10.12.0)
1. Open the private chat, tap ＋ → File, pick anything —
   no size limit online, even 19 GB.
2. Progress %, speed, Pause/Resume and Cancel are shown;
   Hide keeps it sending. Interrupted? Send the same file to
   the same friend again to resume.
3. Friend opens **Private → Transfers**, sees the size, taps
   **Accept**. Received ✓ appears only after hash verification.

### Audio / video call online (10.12.0)
1. Open the private chat, tap 📞 (audio) or 🎥 (video).
2. Calling → ringing → connected only when they accept.
   No net/offline shows "not reachable" honestly.
3. In call: Mute, Speaker, Video on/off, Switch camera,
   End call. Incoming: Accept/Reject; missed calls are
   recorded in the chat.

## Honest limits

- **Not yet proven on real phones end-to-end.** The 2–3 phone mesh test
  (Bluetooth/Wi-Fi delivery, PTT, relay, private hops, low-battery catch,
  background survival on Vivo, Tor bootstrap to 100%, invite-link join on a
  second phone, online/offline bridge delivery) still needs to be run on
  real devices. Automated tests, build, signing and structure are verified;
  phone behaviour is the remaining proof.
- A message can only travel where a path exists: relay phones, a bridge
  phone, or internet. A completely isolated phone cannot be reached.
- iOS is source only: not compiled, not signed, no Tor in the iOS source.
- LoRa support is code-complete but untested without LoRa hardware.
- Desktop has no Tor (the bundled Tor binary is Android-only).
- Satellite connection by app alone is impossible; it needs satellite
  hardware in the phone and the provider's permission.
- Phones have no through-wall infrared sensor, so exact position in another
  room cannot be shown; same-Wi-Fi live location plus signal-strength
  estimates are offered and labelled as estimates.
- Reverse engineering can be made very hard (R8 obfuscation, encrypted
  strings/assets, tamper warnings) but never impossible for any app.
- This APK is debug-signed. Before wide distribution, sign with your own
  release keystore and keep it backed up forever; switching keys later
  forces buyers to reinstall once.

---

## Version

AetherMesh **10.9.0** (versionCode 111), Android 8.0+ (minSdk 26,
targetSdk 34), whole direct-install APK, full size, no internal cuts.
Engineered by Shahriar Hasan.
