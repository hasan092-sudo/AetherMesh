# AetherMesh 10.8.0

**Engineered by Shahriar Hasan**

AetherMesh is an offline-first mesh messenger and walkie-talkie. Phones talk
directly to each other over Bluetooth LE, Wi-Fi Direct / Wi-Fi Aware, and the
local network (LAN), and relay each other's encrypted packets hop by hop, so a
message can travel far beyond the range of a single phone. When internet is
available, an online path (Nostr relays, optionally through Tor) and an
automatic online-to-offline bridge connect distant and offline users into the
same mesh. No account, no phone number, and no central server holding your
messages: conversations live only on the participants' own devices.

This document is the full English README and the 10.8.0 release notes. It
lists every feature, what you can do with the app, how to use each feature
step by step, what is new in this update, and the honest limits.

---

## What's new in 10.8.0

### Add by onion address (new)
You can now message a person using only their .onion address:

1. On their phone: **Settings -> Tor**. Wait until it clearly shows
   **Connected - 100%**. Then **Copy address** (or **My onion QR**).
   Copy/Share/QR stay disabled until Connected 100%, because before
   that the address is not live and nobody can reach it.
2. On your phone: **Private -> Add by onion address** (also on the
   Tor page: "Add by onion address - paste theirs here").
3. Paste the address (or **Scan QR**), optionally write their name,
   tap **Save & open chat**. The address checksum is verified;
   a wrong/tampered address is refused and not saved.
4. Send messages in that chat as usual. They travel through Tor
   directly to the other phone's onion service (port 9735), never
   through mesh/Nostr relays. States are honest: **Queued via Tor**
   (Tor not connected yet or peer unreachable - auto-retry),
   **Sent via Tor** (written to the Tor stream, waiting for their
   app to confirm), and delivered only when their app's
   acknowledgement returns. Both phones need internet and Tor
   Connected 100% for live delivery.

Your own onion address is unique to your phone/install: it is
created on the phone from its own key; two phones getting the same
address is practically impossible (the address carries a checksum
that is verified before any address is accepted).

### Tor connection fix
On some phones Tor showed "could not connect / process stopped"
while an address was already visible. Fixed: private (owner-only)
permissions on Tor data/onion directories, onion keys/state now
persist (no AvoidDiskWrites), single-flight daemon start (no
duplicate daemons fighting for ports on toggle/retry), the real
daemon error reason is captured and shown on the Tor page,
automatic retry with backoff (5s, 15s, 30s, 60s), and a
**Retry Tor** button. The page headline clearly shows
**Connected - 100%** when Tor is really connected; until then the
address is marked "not live yet" and cannot be copied/shared.

### Settings sheet fix
The Settings sheet **Close** button could be cut off at the bottom
edge / nav bar. Sheets now add bottom padding for the nav/gesture
bar inset, so Close is always fully visible.

### Everything from 10.7.0 kept
Five fully separate styles, no fake/demo state, strong R8
obfuscation, Decoy kept, all feature settings default ON,
unlimited relay (private + public), name once, automatic #ID,
invite-only private groups, real background notification.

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

AetherMesh **10.8.0** (versionCode 110), Android 8.0+ (minSdk 26,
targetSdk 34), whole direct-install APK, full size, no internal cuts.
Engineered by Shahriar Hasan.
