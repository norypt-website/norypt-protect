<p align="center"><img src="app/src/main/res/mipmap-xxxhdpi/ic_launcher.png" width="120" alt="Norypt Protect"></p>

<h1 align="center">Norypt Protect</h1>

<p align="center"><b>An open-source, local-only Android application that lets the owner of a device lock or erase it on demand.</b></p>

<p align="center">
  <a href="https://github.com/norypt-website/norypt-protect/actions/workflows/build.yml">
    <img src="https://github.com/norypt-website/norypt-protect/actions/workflows/build.yml/badge.svg" alt="Build status">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/license-GPL--3.0--or--later-blue.svg" alt="License: GPL-3.0-or-later">
  </a>
  <a href="https://github.com/norypt-website/norypt-protect/releases/latest">
    <img src="https://img.shields.io/github/v/release/norypt-website/norypt-protect.svg" alt="Latest release">
  </a>
  <a href="CODE_OF_CONDUCT.md">
    <img src="https://img.shields.io/badge/contributor%20covenant-2.1-blueviolet.svg" alt="Contributor Covenant 2.1">
  </a>
</p>

<p align="center">
  No internet permission. No server. No account. No telemetry.
</p>

---

## Overview

Norypt Protect is an Android security application published by **Norypt** ([norypt.com](https://norypt.com)). It gives the owner of a phone two capabilities that Android does not offer together out of the box: an immediate screen lock, and an owner-initiated factory reset that can be bound to a configurable trigger.

Every function runs on the device. The application declares no `INTERNET` permission, so the Android runtime will not grant it a socket. It has no backend, no account system, and no analytics.

The intended users are people who are responsible for data on a phone they own and who need a supported, auditable way to render that phone's storage unreadable — for example journalists protecting source material, clinicians and lawyers carrying regulated client data, and organisations issuing managed handsets to staff.

> **This application performs an irreversible factory reset.** Read [Intended use and restrictions](#intended-use-and-restrictions) and [Safety model](#safety-model) before installing it on any device.

---

## Editions

This repository is the **free edition** of Norypt Protect: version 1.3 and its security updates, under the GNU General Public License v3. It stays free and open source. It receives security fixes; a protection from Pro is brought over now and then, as `C9` was in 1.3.4.

**1.3.6:** fix for `C9`. Android can restart itself after a system crash (system_server or zygote) while the phone stays on: the boot count goes up and no shutdown notice is sent, so 1.3.5 counted it as a forced restart and an unattended phone wiped 30 seconds later. The kernel keeps running then and unlocked storage stays open, so it is not the case `C9` exists for. The kernel's boot ID now tells the two apart; a held power button still starts the countdown, and a restart during a pending countdown still wipes. A running countdown also no longer gets its full time back from such a restart. Ported from Pro 1.9.2 and checked on a GrapheneOS Pixel 9a.

**1.3.5:** fix for `C9`. A reboot the system makes itself, such as GrapheneOS's auto-reboot, sends apps no shutdown notice, so 1.3.4 counted it as a forced restart: a locked GrapheneOS phone with `C9` armed started the countdown at its own auto-reboot, before the first unlock, and wiped. Every such reboot sends a termination signal from Android's init process first; a small native watcher now records it, and the next start counts as normal. A held power button still starts the countdown. The countdown screen also no longer covers its timer and Cancel with the unlock keyboard. Ported from Pro 1.9.1, where it was checked on a GrapheneOS Pixel 9a (auto-reboot, `adb reboot`, power-menu restart and held power button).

**1.3.4:** new trigger `C9`, wipe after a forced restart. A locked phone with the power menu blocked can still be forced off by holding the power button, alone or with a volume key, until it restarts. Norypt now records every clean shutdown; a start without that record opens a 30-second countdown on the lock screen, before the first unlock too. Only unlocking the phone cancels it, and any restart while it is pending wipes at the next start. A crash or a power loss looks the same and starts it too. Off by default; Device Owner only. See [docs/design/2026-11-12-forced-restart-design.md](docs/design/2026-11-12-forced-restart-design.md).

**1.3.3:** the Timeline's restart entry says protection was on before the first unlock, instead of "monitoring resumed" at the unlock time; restarts that were never unlocked read "Booted, never unlocked".

**1.3.2 (security update):** protection no longer waits for the first unlock after a restart. A Device Owner install starts at boot, before the PIN is entered: wrong PINs count towards `B1` and `A11`, `B4` notifies, `C3` and `A9` watch, `C4` and `C6` keep their alarm and countdown, and a queued wipe is retried. See [Safety model](#safety-model).

**1.3.1 (security update):** the panic tile asks for the App PIN before every wipe, locked or unlocked; pairing a panic app (`A5`) needs the trigger armed, shows the app's package and signing-key fingerprint, asks for an explicit confirmation and then the App PIN, and allows one prompt a minute; a queued wipe keeps the dry-run setting it was triggered with, a queued real wipe is never downgraded or settled by a later dry-run, and the Wipe tab can cancel it behind the App PIN; the build verifies dependency signatures against a committed keyring and the Docker image's downloads against pinned checksums.

Newer versions (1.4 and later: the sensitive space, duress PIN, SIM-swap trigger, always-on VPN control and more) are **Norypt Protect Pro**, a paid edition published by Norypt under its own license. See [norypt.com](https://norypt.com) for details.

## Intended use and restrictions

Norypt Protect is published for lawful use on devices the operator owns or is authorised to administer. This section explains what the app is made for and what we ask of you. It adds no conditions to the licence: your rights to use, study, change and share the software are those of the GPL-3.0-or-later.

**This software is intended for:**

- Protecting data on a device you personally own.
- Administering devices you have been given written authority to administer, such as a corporate fleet under an acceptable-use policy that the device's user has accepted.
- Security research, teaching, and independent audit of the techniques it uses.

**We ask you not to use it to:**

- Install, configure, or trigger the application on a device belonging to another person without that person's knowledge and consent. This includes partners, family members, employees, and children. See [Not a monitoring tool](#not-a-monitoring-tool).
- Destroy data in order to obstruct a lawful investigation, defeat a preservation order, or interfere with any other legal process. Destroying evidence is a criminal offence in most jurisdictions and is solely the acting party's responsibility.
- Deny another person access to a device or to their own data, including for extortion.
- Interfere with a device's ability to reach emergency services. See [Emergency services](#emergency-services).

Whether a given use is lawful depends on your jurisdiction and your relationship to the device and its data. The maintainers provide no legal advice and accept no liability for how the software is used; the GPL-3.0 warranty disclaimer in [LICENSE](LICENSE) applies in full.

### Not a monitoring tool

Norypt Protect is frequently mistaken for the opposite of what it is, so this point is stated plainly.

The application **cannot observe a person**. It has no capability to read messages, record audio or video, capture the screen, resolve location, or exfiltrate anything. This is not a policy promise — it is enforced by the manifest and is verifiable in one command:

```bash
aapt dump permissions norypt-protect-1.0.0.apk | grep -E 'INTERNET|LOCATION|CAMERA|RECORD_AUDIO|READ_CONTACTS'
# Expected output: nothing.
```

There is no `INTERNET` permission, so even a hypothetical compromise of the application could not transmit data off the device. The same list is rendered on the in-app **Trust Report** screen, read live from `PackageManager` on the running binary.

Some features are commonly flagged as stalkerware patterns. Each exists for the device's own owner and does nothing until that owner turns it on or opens it; whatever it changes, the owner can undo:

| Feature | What it actually does | Why it is not covert monitoring |
|---|---|---|
| Hide from launcher | Disables the application's own `activity-alias`, removing its icon from the app drawer. | Standard `PackageManager.setComponentEnabledSetting` on the app's own component. It hides the *configuration UI* from someone handling the unlocked phone. It collects nothing. The owner reaches the app again through Settings → Apps → Norypt Protect → the gear icon, or by tapping its ongoing notification, and can show the icon again from there. |
| Decoy-app tripwire (`A10`) | Polls `UsageStatsManager` for a single package name the owner chooses, and triggers a wipe if that package is opened. | It matches one owner-nominated package name. It reads no content from that app or any other, and reports nothing anywhere. |
| Tamper timeline | Records, on the owner's own device and only after the owner turns it on, events the operating system already reports to any app: boots, unlocks, failed unlocks, USB connections, SIM changes, biometric and screen-lock changes. A second switch adds entries from Android's own security log, which only a Device Owner can read: failed unlocks, startups with the verified-boot state, USB debugging commands, certificate authorities, storage mounts and failed wipes. | Off by default. Shown only in the app's own Timeline tab, stored encrypted on the device, cleared with the App PIN, never transmitted. It reads no messages, calls, location, keystrokes, or other apps' data; app starts and Wi-Fi and Bluetooth connections are left out of the security log on purpose. It exists so an owner can tell whether their own phone was handled while out of their hands. |
| Lockdown mode | Makes the owner's device show a blank screen until the owner enters their App PIN, using Android's standard Device Owner lock-task API. | Enabled by the owner, from the app, with a warning and the App PIN, on a device they administer. It is the same kiosk mechanism Android offers every device-management product, and the owner always has an exit (hold, PIN, Exit). Using it to lock another person out of a device they use is prohibited under [Intended use and restrictions](#intended-use-and-restrictions). |
| App audit | Lists the apps that hold powerful access: device admin, accessibility, keyboard, notification access, always-on VPN, sensitive permissions, and installs from outside an app store. | Read-only and on screen only: nothing is stored or sent. It reads what Settings shows about each app, never an app's content, and links to the system page where the owner can take access away. |
| Location off while locked | Switches location services off when the screen goes off and back on at unlock, if they were on. | Flips the system location switch as Device Owner. The app holds no location permission and never reads a location. |

If you believe this application has been installed on your device without your consent, see [SECURITY.md](SECURITY.md) for how to identify and remove it.

### Emergency services

Norypt Protect includes an optional Device Owner setting that disables Android's **Emergency SOS gesture** — the "press power five times" shortcut, stored as `Settings.Secure.emergency_gesture_enabled`.

**This does not disable emergency calling.** Dialling emergency services from the dialer, and the *Emergency* button on the lock screen, are separate Android subsystems that this application does not touch and cannot affect.

The setting exists for one reason: the application's own optional power-button trigger (`C3`) uses the same five-press gesture, and leaving both enabled makes the two collide. The setting is off by default, is presented with this explanation in the UI, and can be reverted at any time in Settings → Safety & emergency. If you do not enable the `C3` trigger, leave it alone.

Lockdown mode uses Android's lock-task API, which keeps the lock screen's emergency-call path available by design. That path was not exercised in the 1.1 verification below; test it on your own device before relying on it, and the in-app panel says the same.

---

## Safety model

The destructive path is deliberately hard to reach by accident.

- **Dry-run is ON for every fresh install.** Every trigger — manual hold-to-wipe, scheduled, and external broadcast — emits a local test broadcast (`com.norypt.protect.action.WIPED_DRYRUN`) and erases nothing, until the owner turns dry-run off in the Wipe tab. The switch needs the App PIN in both directions, and Home says when dry-run is on. A misconfigured trigger on an unattended fresh install cannot reset the phone.
- **A real wipe requires Device Owner.** On Android 14 and later, `wipeData()` no longer factory-resets user 0. Only a promoted Device Owner can call `wipeDevice()`, and promotion requires a deliberate ADB command on a device with no accounts (see [Tier 2](#tier-2--device-owner)).
- **The App PIN gates configuration.** After the system unlock, the app requires its own PIN before revealing configured triggers or wipe options, and asks again once the screen has gone off or the app has been left for 30 seconds. Every PIN prompt shares one lockout: eight wrong entries block PIN entry for five minutes. Trivial PINs (one repeated digit, a straight sequence, a repeated short block) are refused at setup.
- **Countdown and cancel window.** The low-battery trigger (`C4`), the unlock-deadline trigger (`C6`) and the unlocked-too-long trigger (`A8`) show a full-screen countdown (60 seconds by default, 15 to 600) that the screen-lock credential cancels. Back does not end it, and a countdown that is closed resumes where it was instead of starting over. Locking the phone ends `A8`'s countdown; unlocking or charging ends `C4`'s. The forced-restart trigger (`C9`) has a fixed 30-second countdown with no pause: opening the unlock screen does not hold it, only the phone being unlocked ends it, and a restart while it is pending wipes at the next start instead of starting it again.
- **Settings stay in safe ranges.** Number settings are saved when editing ends, not on every keystroke, and are clamped: at least 3 failed attempts for `B1`, 2 for `A11`, 15 minutes for `A8`, 15 seconds for any countdown.
- **Lockdown mode always has an owner exit.** Holding a finger on the blank screen for three seconds and entering the App PIN opens a panel with an Exit button. It is the same PIN that gates every other setting, and it is the only way out short of a factory reset, which the warning says before the mode is enabled.
- **External triggers are bound to a key.** `A7` requires the signature-level permission `com.norypt.protect.permission.TRIGGER`, so only an app signed with the Norypt key can send it. `A5` (PanicKit) fires only for the one app the owner paired with the App PIN, identified by its signing certificate; an app later installed under the same name cannot inherit the pairing.
- **Armed means able to fire.** A trigger that is armed but cannot fire (no code, no pairing, a missing permission) says why on the Triggers tab, and Home counts only triggers that can fire.
- **Protection before the first unlock.** Since 1.3.2, on a Device Owner install, `B1`, `A11`, `B4`, `C3`, `A9`, `C4`, `C6` and a queued wipe work from boot (and `C9` since 1.3.4), before the PIN is entered after a restart. For that, their switches and limits, the wrong-PIN count and the queued-wipe record live in Android's device-protected storage, which the phone opens at boot; it is encrypted with the device's hardware-bound key, not with the screen lock. The App PIN, the SMS code, the PanicKit pairing and every other setting stay in the encrypted file, readable only after the first unlock, and the triggers that need them wait for it. Trade-offs: `A6` cannot fire then, because Android holds incoming texts until the first unlock; on GrapheneOS, USB data is blocked while locked, so `A9` stays inert; no `C4` or `C6` countdown starts in the first 5 minutes after a restart, and `A9` ignores a cable that was already plugged in at boot for 2 minutes, so radios and the USB port coming up are not read as evidence. A countdown shown before the first unlock is cancelled by unlocking the phone: its Cancel button raises the unlock screen. Timeline entries recorded then are kept in device-protected storage and moved into the Timeline at the first unlock.

**There is no PIN recovery.** The App PIN is derived with PBKDF2-HMAC-SHA256 (120,000 rounds) and bound to the Android Keystore. A recovery path would also be an attacker's path, so none exists. A forgotten PIN means factory-resetting the phone.

---

## Verifiable privacy claims

The in-app **Trust Report** (Protect tab → *Trust report*) lets any user confirm the following on their own device, with no network round-trip.

| Claim | How it is verified |
|---|---|
| No `INTERNET` permission | `PackageManager.getPackageInfo(GET_PERMISSIONS)`, shown as a pass/fail check |
| No location permission (fine, coarse, background) | Same mechanism |
| No contacts, microphone, or camera permission | Same mechanism |
| Complete permission list | Scrollable list of every permission the APK declares |
| Signing certificate | SHA-256 fingerprint, comparable against the values in [Release verification](#release-verification) |
| Binary is not repackaged | The app refuses to launch if its signing certificate does not match the pinned release fingerprint in [`SelfVerification.kt`](app/src/main/kotlin/com/norypt/protect/security/SelfVerification.kt). Debug builds bypass the pin so local development works. |

Supporting hardening:

- `EncryptedSharedPreferences` for all configuration — AES-256-SIV for keys, AES-256-GCM for values.
- R8 strips `Log.*` calls from release builds. Diagnostic counters exist only in debug builds; a release build writes nothing but its encrypted configuration and, if the owner turns it on, the encrypted timeline. A build gate fails if a counter key reaches the release dex.
- Nothing of the app is included in cloud backups or device-to-device transfers.
- Lock-screen notifications that would reveal the app's state (armed, wipe failed, failed unlocks) are hidden on the lock screen.
- Device Owner never auto-grants other apps' permissions. Versions up to 1.1.1 set the device-wide auto-grant policy, which also locked each grant so Settings could not revoke it. From 1.2.1 the first start resets the policy, unlocks those grants (apps keep their access; the owner can now take it away) and asks the owner to review them.
- No third-party analytics, crash reporting, or advertising SDKs. The dependency graph is short and pinned in [`gradle/libs.versions.toml`](gradle/libs.versions.toml), with checksums and the publishers' signing keys in [`gradle/verification-metadata.xml`](gradle/verification-metadata.xml) (keys in `gradle/verification-keyring.keys`; key servers are off, so verification needs no network). Artifacts that are unsigned, or whose key no key server could supply, are checked by checksum only.

---

## Compatibility

| Item | Value |
|---|---|
| Minimum Android | 13 (API 33) |
| Target SDK | 35 |
| Verified on | Android 16 (API 36) — Pixel 9a running GrapheneOS, Pixel 9 running stock. Android 17 (API 37) — Pixel 10a running stock, for the 1.1 features |
| Devices | Universal. Pixel, Samsung, Sony, Xiaomi, OnePlus, Motorola, and AOSP derivatives including LineageOS, GrapheneOS, and CalyxOS |
| License | [GPL-3.0-or-later](LICENSE) |

The application detects GrapheneOS via `PackageManager.hasSystemFeature("grapheneos.version")` and adjusts its guidance where that platform's hardening changes behaviour. Stock Android users see no GrapheneOS notes.

---

## Privilege tiers

The application runs in two tiers with different feature sets, detects its own tier at runtime, and marks every Device-Owner-only control with a badge in the UI.

### Tier 1 — Device Admin

Activated from Android Settings. No computer required.

1. Settings → Apps → See all apps → **Norypt Protect** → **Restricted settings** (Android 14+) → confirm with your PIN.
2. Open Norypt Protect → **Enable** → Settings → Security → Device admin apps → **Activate**.

Hardened ROMs remove the Restricted-settings toggle. The app detects this and displays the equivalent one-line command:

```bash
adb shell dpm set-active-admin --user 0 com.norypt.protect/com.norypt.protect.admin.ProtectAdminReceiver
```

Tier 1 provides instant screen lock (in-app, launcher shortcut, and Quick Settings tile), launcher shortcuts and the app-internet permission monitor. On Android 14 and later a Device Admin cannot factory-reset, so wipe controls are hidden and the tile is unavailable until Tier 2.

### Tier 2 — Device Owner

Required for the full feature set, including a real factory reset. Promotion is a deliberate one-time operation from a computer.

Android refuses `set-device-owner` unless **all four** preconditions hold: no other Device Owner is set, no accounts exist on user 0, no managed profile exists, and no secondary users or guest sessions exist. A factory reset is the most reliable way to reach that state; a phone that has never had an account added also qualifies.

```bash
# 1. Confirm no other Device Owner exists. Output must be empty.
adb shell dpm list-owners

# 2. Promote Norypt Protect to Device Owner.
adb shell dpm set-device-owner com.norypt.protect/com.norypt.protect.admin.ProtectAdminReceiver

# 3. Grant the secure-settings write used by the Emergency SOS gesture toggle (C2).
adb shell pm grant com.norypt.protect android.permission.WRITE_SECURE_SETTINGS
```

If step 2 fails, the message identifies the unmet precondition. `already set` means another Device Owner is active. `already accounts` means an account must be removed in Settings → Passwords & accounts. `Unknown admin` means the installed package does not match — usually a debug variant is installed instead of the release build.

Tier 2 additionally provides the real `wipeDevice()` path, USB data lockdown, safe-boot blocking, power-menu suppression while locked, lockdown mode, the app-installation block, the Emergency SOS gesture toggle, the duress and failed-attempt thresholds, uninstall and factory-reset protection, and the remaining triggers listed below.

---

## Features

### Manual actions

- **Lock now** — immediate screen lock.
- **Wipe** — owner-initiated factory reset with configurable scope. Internal storage always; external SD card and eSIM profiles optional.
- **Lockdown** — disable USB data on demand (Tier 2).
- **Lockdown mode** — on a device you own or administer, the screen shows nothing but black: no launcher, no notification shade, no quick settings, no recents, no power menu, no user switching. Survives reboots. Holding a finger anywhere on the blank screen for three seconds and entering the App PIN opens a panel to reach Settings, switch user, open Norypt Protect, or exit. Implemented as a Device Owner lock-task kiosk (Tier 2).
- **Block app installation** — refuses every install on the owner profile, including sideloading, app stores and `adb install`, so malware, extraction tools and exploits that need a payload cannot land. It also blocks updates, including updates to Norypt Protect itself; turn it off before updating. App PIN required either way (Tier 2).
- **Anti-snatch** — locks the screen the instant the phone is yanked or dropped, from the accelerometer. Listens only while the phone is unlocked and the screen is on. Three sensitivity presets. Requires Tier 1.

### Tamper timeline

An optional, local, encrypted record of events that show whether the phone was handled while out of its owner's hands: boots (with the time the previous session was last seen, since shutdowns cannot be observed on modern Android), boots that happened while the app was not running, unlocks and failed unlocks, USB connections and whether they negotiated data while locked, SIM removal, insertion or carrier change, fingerprint or face enrollment changes, screen-lock changes, USB debugging being turned on, clock changes, app updates, and the app's own actions. It is off by default, is turned on from the Timeline tab, and is cleared with the App PIN.

It sees only what Android reports to an application. It cannot see bootloader-level, firmware-level, or hardware attacks; a phone imaged through a bootloader exploit and put back shows nothing. For that, use hardware attestation such as [GrapheneOS Auditor](https://attestation.app), which verifies the OS and firmware from a second device and also works on many stock phones.

### Android's security log in the Timeline

With the Timeline on, a second switch adds Android's own security log (Tier 2): failed unlocks, including those before the first unlock after a restart; the verified-boot state at every start; USB debugging activity, one entry per ten minutes with the number of commands and the first one; certificate authorities added or removed; storage mounted; failed wipes. Android hands entries over in batches, so they can appear up to a couple of hours late. App starts, Wi-Fi and Bluetooth connections and network activity are not imported. The log is unavailable while another, unaffiliated user exists on the phone.

### Triggers

Thirteen triggers plus the tile and the launcher shortcuts, each armed and disarmed individually, all subject to the dry-run default.

| ID | Trigger | Tier |
|---|---|---|
| `A3` | Quick Settings tile | 1 |
| `A4` | Launcher long-press shortcuts (Lock, Wipe) | 1 |
| `A5` | External panic broadcast, PanicKit-compatible | 2 |
| `A6` | Secret SMS code | 2 |
| `A7` | External broadcast trigger | 2 |
| `A8` | Device stayed unlocked beyond a threshold — countdown with cancel window | 2 |
| `A9` | USB data connected while locked | 2 |
| `A10` | Decoy-app tripwire | 2 |
| `A11` | Duress threshold — wipe at a lower wrong-PIN count than the system limit | 2 |
| `B1` | Maximum failed unlock attempts | 2 |
| `B4` | Failed-authentication notification | 1 |
| `B5` | App-internet permission monitor, checked when apps are installed or updated | 1 |
| `C3` | Power button pressed five times | 2 |
| `C4` | Low-battery dead-man switch with 60-second countdown and cancel window | 2 |
| `C6` | Not unlocked for N hours (default 12) — countdown with cancel window, for a phone seized, lost or left behind | 2 |
| `C9` | Forced restart — the phone restarted without shutting down (the power button held, alone or with a volume key, until it restarts). A 30-second countdown starts at the lock screen as soon as Norypt is up, before the first unlock; only unlocking cancels it, and any restart while it is pending wipes at the next start. A kernel crash or a power loss looks the same and starts it too. A restart the system makes itself, such as GrapheneOS's auto-reboot, is a normal restart (since 1.3.5; 1.3.4 counted it as forced), and so is Android restarting itself after a system crash with the phone still on (since 1.3.6; up to 1.3.5 an unattended phone could wipe) | 2 |

`A7` accepts intents only from applications signed with the same key. `A5` accepts only the PanicKit app the owner paired with the App PIN, checked against its signing certificate; pairing is offered only while `A5` is armed. The tile (`A3`) asks for the App PIN before a wipe.

The notification-listener stub (`B6`) and the work-profile wipe (`A12`) were removed in 1.2.0: the first asked for access to every notification and used none, and nothing read the second's switch.

### Spyware shield and app audit

Two Device Owner switches allow only approved accessibility services and keyboards, the two channels stalkerware and keyloggers rely on; system ones are always allowed. Nothing is switched off silently: Android refuses the policy while an outside service or keyboard is on and not approved, so the app lists it and the owner approves it or turns it off first. The app audit lists every app with powerful access and why, with a link to its system page. It finds risky access, not mercenary spyware that hides inside the system; that needs a forensic examination.

### Privacy checkup

One screen checks the device and Bluetooth names, USB debugging, screen-lock strength, security-patch age, always-on VPN, Private DNS, lock-screen notification content, Smart Lock and 2G, with a fix where the app can apply one and a Settings link otherwise. Every status is read back from the system, so a fix that did not take stays flagged. On GrapheneOS it lists auto reboot, the USB-C port setting, the duress PIN and 2-factor fingerprint unlock, which no app can read, for the owner to confirm. There are no Wi-Fi checks: listing saved networks needs the location permission. An optional switch turns location services off while the screen is off (Tier 2).

---

## Verification results

Version 1.0 was verified end to end on two Android 16 / API 36 handsets.

| Trigger | Pixel 9a (GrapheneOS) | Pixel 9 (stock) | Notes |
|---|---|---|---|
| `A3` Quick Settings tile | Dry-run pass | Dry-run pass | `requestAddTileService()` auto-add works on stock; GrapheneOS returns `TILE_NOT_ADDED` and the tile must be dragged manually |
| `A4` Launcher shortcuts | Dry-run pass | Dry-run pass | Required a per-variant `shortcuts.xml` overlay for the `.debug` applicationId |
| `A6` Secret SMS | Dry-run pass | Dry-run pass | Real SMS delivery untested; the match-and-trigger path is identical |
| `A9` USB while locked | Real wipe confirmed | Real wipe confirmed | GrapheneOS requires Settings → Security → USB peripherals when locked → Enabled |
| `A10` Decoy tripwire | Dry-run pass | Dry-run pass | Requires a Usage Stats grant and an exact package name |
| `A11` Duress threshold | Dry-run pass | Not run | Verified by wrong-PIN sequence |
| `B1` Failed unlocks | Dry-run pass | Not run | Shares a subsystem with `A11` |
| `B4` Failed-auth notice | Pass | Not run | |
| `B5` Internet monitor | Pass, ~10 s | Pass, ~10 s | The reactive `PackageChangedReceiver` path was removed; see below |
| `B6` Notification listener | Binding confirmed | Not run | Stub |
| `C3` Power × 5 | Real wipe confirmed | Dry-run pass | |
| `C4` Low-battery dead-man | Real wipe confirmed | Not run | The countdown's battery read uses the sticky broadcast rather than `BATTERY_PROPERTY_CAPACITY` so it is testable |
| `C2` Emergency SOS gesture | Cached fallback | Direct read | GrapheneOS scopes the secure read; the app falls back to a cached value |
| Uninstall protection | `DELETE_FAILED_APP_PINNED` | Not run | |
| Tier 2 hardening set | Pass | Not run | Same APIs; no platform difference expected |
| Launch PIN and biometric | Pass | Pass | |
| Trust Report | Pass | Pass | |

Real-wipe tests were performed on dedicated test handsets. See [docs/smoke-test-wipedata.md](docs/smoke-test-wipedata.md) for the procedure.

### Version 1.1 — Pixel 10a, Android 17 (API 37), stock, Device Owner

Verified on 2026-09-14 with dry-run on throughout. Every "pass" below was read back from the device's own tamper timeline or from `dumpsys`, not from the app's own UI. The design behind these features is in [docs/design/2026-09-14-timeline-lockdown-motion-design.md](docs/design/2026-09-14-timeline-lockdown-motion-design.md).

| Feature | Result | Notes |
|---|---|---|
| Tamper timeline | Pass | Boot entry after a reboot with the previous session's last-seen time; failed unlocks from the Device Owner callback; unlocks; a USB data link (adb) connecting and disconnecting; app updates; every lockdown and install-block change |
| `C6` unlock deadline | Pass | Forced check launched the full-screen countdown over the lock screen with its notification; it expired into a dry-run wipe with reason `unlock.deadline` |
| Lockdown mode | Pass | Kiosk engaged; Home and Recents stayed on the blank screen; 3 s hold → App PIN → panel; Settings excursion released lock task and Home re-applied it; Exit restored the launcher and cleared every policy; survived a reboot |
| Block app installation | Pass | `adb install`, `pm install` and `pm install --user 0` refused with "User restriction prevents installing"; installs succeed again once off |
| Anti-snatch | Pass | Locked the screen on a real pull of the phone; the listener arms only while unlocked and re-arms after each unlock |
| PIN-guarded toggles | Pass | Warning, then App PIN, through the real UI |
| `A7` external broadcast from ADB | Not fired | The shell does not hold the signature permission on Android 17, so `am broadcast` is refused. That is the control working; test `A7` with a same-key companion app |
| SIM change, biometric change | Not run | No SIM and no enrolled biometric on the test device |
| Emergency call from the lock screen under lockdown | Not run | See [Emergency services](#emergency-services) |

### Version 1.2 hardening — Pixel 10a, GrapheneOS (Android 17), Device Owner

Verified on 2026-10-02 with the debug build and dry-run on, read back from `dumpsys`, the activity stack and the device's own timeline.

| Check | Result | Evidence |
|---|---|---|
| Permission policy after promotion | Pass | `Permission policy: {0=0}` (ask the user); Norypt's SMS and Bluetooth grants not fixed |
| Armed notification on the lock screen | Pass | `vis=SECRET` |
| Shortcut screen from another app | Pass | `am start` from the shell refused: the activity is not exported |
| Launcher Lock shortcut | Pass | Long-press, Lock: the phone went to `Dozing` |
| Old `action` extra on the main screen | Pass | Ignored; the phone stayed awake on the PIN gate |
| Way back in with the icon hidden | Pass | `APPLICATION_PREFERENCES` (the Settings gear) opens the gated main screen |
| `A8` on an unlocked phone | Pass | Countdown started directly by the Device Owner, alert id 5006 posted |
| Countdown while the credential prompt is open | Pass | No wipe 18 s past the original deadline; it resumed after the prompt closed |
| Back on the countdown | Pass | Still on top after two presses |
| Expiry | Pass | `WIPE_TRIGGERED "unlocked.timer" (dry-run: nothing erased)`, stored as an Alert |
| Locking ends `A8`'s countdown | Pass | The 30 s screen timeout locked the phone; the countdown ended without a wipe |

Not exercised on a device: PanicKit signer binding and USB-while-locked.

**Repair of the old auto-grant policy — Pixel 9a, GrapheneOS, updated from 1.1.0 (2026-10-02).** 1.2.0 reset the policy to "ask" (`Permission policy: {0=0}`) but left 41 grants on other apps fixed by policy, so Settings could not revoke them, and its own permission cleanup killed its first start. With 1.2.1 the update started the service without the app being opened and without any process being killed, the locked grants on other apps went from 41 to 0, and the review notice was posted.

### Version 1.3 — Pixel 10a, GrapheneOS (Android 17, API 37), Device Owner

Verified on 2026-10-03 with the debug build and dry-run on, after a factory reset, read back from `dumpsys`, the policy engine, the screens (UI automation) and the device's own timeline.

| Check | Result | Evidence |
|---|---|---|
| Keyboard shield with an unapproved outside keyboard on | Pass | Android refused the policy; the switch stayed off and nothing was stored |
| Approval, and the block in Settings | Pass | The approval dialog listed the keyboard; the policy engine then showed `permittedInputMethods` set by Norypt; Settings › Keyboard apps showed "Controlled by admin" and refused it with "Blocked by work policy" |
| Removing an approval that is in use | Pass | Refused with "Simple Keyboard is still switched on. Turn it off in Settings first."; accepted once the keyboard was off (list `[]`) |
| Shields off | Pass | Both permitted lists back to `null` (no restriction) |
| App audit | Pass | User apps: only the sideloaded keyboard, "Keyboard: sees everything you type" and "Not installed from an app store"; Norypt never listed; 40 entries with system apps; App info opens the system page |
| Security log: failed unlock | Pass | One wrong PIN appeared once, as "Failed unlock by PIN, pattern or password", with no duplicate entry from the app |
| Security log: USB debugging, restart, off and on | Pass | Commands grouped with the first one shown; after a restart, "Verified boot: yellow, dm-verity: enforcing"; no duplicates after the restart or after turning the log off and on; each change of the switch leaves a Timeline entry |
| Security log with a second user | Pass | A guest user paused Android's log: the switch said "Unavailable while another, unaffiliated user exists", turning it on left it off, and the app recorded failed unlocks itself; with the guest removed the log worked again |
| Timeline switched off | Pass | The security log went off with it and its switch read "Turn on Record timeline first." |
| Location off while locked | Pass | Location mode 3 → 0 while locked → 3 after unlock, with no "Apps can access your location" notice; left off before locking, it stayed off |
| Checkup readings | Pass | Every item matched the device: names, USB debugging, screen lock, patch date, VPN, Private DNS, lock-screen content (hidden by GrapheneOS's default), 2G and the four GrapheneOS items |
| Checkup fixes and undo | Pass | Device name set with `WRITE_SECURE_SETTINGS`; without it About phone opened and the item stayed Attention; keyguard flags 8 and 16 applied, combined to 24 and undone separately; 2G restriction added and removed; Bluetooth name read and set once Nearby devices was allowed |
| Nearby devices refused twice | Pass | The second refusal opened App info, with "Nearby devices is not allowed. Allow it under App info › Permissions." |
| Navigation and counts | Pass | The audit opens from the checkup, the shield and the review card, and Back returns to the opener; the Home card count follows the checkup (5 → 4 after a confirmation) |
| Crashes | Pass | None in the crash buffer during the session |

Not exercised on a device: Android 13 (where 2G offers no fix; covered by unit tests), an outside accessibility service, and a pre-reboot log import on a device that keeps those logs (the Pixel 10a returned nothing newer than what had already been imported).

### Version 1.3.2 — protection before the first unlock

Covered by unit tests: which settings live in device-protected storage and that nothing secret does, the move of an existing 1.3.1 settings file, the wrong-PIN count and the queued wipe on a store whose encrypted half is still locked, the Timeline queue, the start-up grace and the boot-cable rule for `A9`.

Checked on a freshly reset Pixel 9a with GrapheneOS (Android 16), debug build as Device Owner, dry-run on except for the last check:

| Check | Result | Evidence |
|---|---|---|
| Update from 1.3.1 | Pass | Every armed switch, the `B1` limit and the Timeline switch were in device-protected storage afterwards and unchanged; the encrypted file kept only the other settings |
| Service before the first unlock | Pass | The service started at boot with the user still locked, and the `C4` alarm kept running every minute or two while locked |
| `B1` before the first unlock | Pass | Three wrong PINs at the lock screen were counted 1, 2, 3 and the third fired a simulated wipe; the count reset after the unlock |
| `C3` before the first unlock | Pass | Five power presses at the lock screen fired a simulated wipe |
| `C6` before the first unlock | Pass | With the last unlock 13 hours back (limit 12), the countdown appeared over the lock screen 5 min 26 s after boot, after the start-up grace; Cancel raised the unlock screen and unlocking ended it, with no wipe |
| Timeline queue | Pass | Entries recorded before the first unlock appeared after it, with their original times |
| Real wipe before the first unlock | Pass | Dry-run off, `B1` at 3: three wrong PINs at the lock screen factory-reset the phone |
| Crashes | Pass | None in the crash buffer |

Not exercised on a device: `A9` (GrapheneOS blocks USB data while locked), `A11` (the same wrong-PIN count as `B1`, covered by unit tests) and the `C4` countdown (a low battery cannot be simulated before the first unlock).

### Version 1.3.4 — wipe after a forced restart

Unit-tested: the decision at each start (a clean shutdown, a hardware reset, a boot Norypt never reached, a restart while the countdown is pending, a service restart within one boot, the first start with this code) and the wipe without the screen past the deadline. The device check below was made on a Pixel 9a (GrapheneOS, Android 16) with a Device Owner debug build of the same trigger code:

| Check | Result |
|---|---|
| Restart reason readable by an app | No: SELinux denies it, so Norypt records clean shutdowns itself |
| Clean restart | Pass: shutdown recorded, no countdown at the next start |
| Power held; power + volume down; power + volume up | Pass: none left a clean-shutdown record |
| Forced restart, then unlock | Pass: countdown right after boot, cancelled by unlocking with 20 s left; "Forced restart" in the Timeline |
| Forced restart, countdown left alone | Pass: dry-run wipe 30.2 s after the countdown started |
| Restart during the countdown | Pass: the next start wiped at once (dry-run) |
| Screen turned off during the countdown | Pass: dry-run wipe 34 s after the countdown started |
| Real wipe | Pass: the phone factory-reset itself at the end of the countdown |

### Version 1.3.6 — Android restarting itself is not a forced restart for `C9`

Unit-tested (`UserspaceRestartTest`): a userspace restart (same kernel boot_id, boot count up) starts nothing, a held-power reset counts down, a restart during a pending countdown still wipes, and a running countdown gets no fresh grace. Device-checked on a Pixel 9a (GrapheneOS, Android 17) with the Device Owner debug build, `C9` armed, phone locked, dry-run on. A userspace restart was made with `am hang --allow-restart`: system_server hangs and its watchdog restarts Android, as after a real system crash:

| Check | Result |
|---|---|
| Update from 1.3.5 while locked, then a userspace restart | Pass: the watched boot was paired with its kernel at the update; same boot_id, boot count up; no countdown |
| Userspace restart while the countdown is pending | Pass: the next start wiped at once (dry-run), twice |
| `adb reboot` | Pass: new boot_id, clean mark; no countdown |
| Held power button | Pass: new boot_id, no mark; countdown at the lock screen, cancelled by unlocking |

The same trigger code was checked in more depth in Pro 1.9.2 on the same phone (several userspace restarts in a row, a power-menu restart, a held power button after a userspace restart, and the last-unlock and Timeline fixes found there).

### Android 14+ platform findings

These platform behaviours shaped the current design. They apply to stock Android and GrapheneOS alike and are documented here because they are not obvious from the Android reference.

1. **`DevicePolicyManager.wipeData(flags)` no longer factory-resets user 0.** It removes only the calling user and throws `IllegalStateException: User 0 is a system user and cannot be removed`. The replacement is `wipeDevice(flags)` (API 34+), used on Android 14+ with `wipeData` retained as the Android 13 fallback.
2. **`ACTION_SHUTDOWN` reaches only receivers registered at runtime, not manifest ones.** The early shutdown trigger (`C5`) declared its receiver in the manifest and never fired, so it was removed. A wipe *during* a shutdown is still not possible, but a running app is told before every clean shutdown; since 1.3.4 the service records it, and a boot without that record is a forced restart (`C9`). A reboot init performs itself, such as GrapheneOS's auto-reboot or `adb reboot`, skips the framework and broadcasts nothing; 1.3.4 counted it as forced, so a locked GrapheneOS phone with `C9` armed could wipe at its own auto-reboot. On current Android (checked on GrapheneOS, Android 17) such a reboot sends SIGTERM from init (pid 1) to every process group before any SIGKILL, and since 1.3.5 a small native watcher in its own process group records it. Android's own restart reason (`sys.boot.reason`) is not readable by apps, and would not help: an auto-reboot and a Samsung Power + Volume Down reset both report plain `reboot`.
3. **`PACKAGE_ADDED` manifest receivers are filtered for third-party applications** even with `QUERY_ALL_PACKAGES` granted. The `B5` reactive path was removed; polling catches new installs within roughly one tick.
4. **A Device Owner does not stop the owner from adding users, and any user not affiliated with it pauses the security log.** `setSecurityLoggingEnabled(true)` still succeeds and `isSecurityLoggingEnabled` still returns true, but no batch arrives and retrieval throws `SecurityException`. Norypt asks for a batch when the switch is turned on and whenever a user is added or removed, and records failed unlocks itself while the log is not delivered.
5. **`DevicePolicyManager.setLocationEnabled(true)` posts "Apps can access your location — Contact your IT admin to learn more" every time it turns location on.** Writing the location setting with `WRITE_SECURE_SETTINGS` does not, so "location off while locked" does that when provisioning granted the permission.
6. **`adb shell ime enable` can switch on a keyboard the Device Owner did not permit.** Settings refuses it ("Blocked by work policy"); the shell is a privileged path the policy does not cover, and USB debugging should be off on a phone in use.

---

## Install

Download the signed APK from the [Releases page](https://github.com/norypt-website/norypt-protect/releases/latest) and run **both** checks before installing.

```bash
# 1. Hash check — detects a replaced download.
sha256sum norypt-protect-1.0.0.apk
# Compare against the value on the release page and on norypt.com/protect.

# 2. Signature check — proves the APK was signed by the Norypt release key.
#    Requires Android SDK build-tools on PATH.
apksigner verify --print-certs norypt-protect-1.0.0.apk
```

A matching hash alone is necessary but not sufficient. `apksigner verify` is what establishes authorship. Both must pass. Then install with `adb install norypt-protect-1.0.0.apk`, or open the APK from the phone's file manager.

An F-Droid listing with reproducible-build verification is planned for the next release cycle, alongside a Norypt-hosted repository for users who want updates directly from [norypt.com](https://norypt.com).

---

## Release verification

Official releases are signed with one certificate.

```
SHA-256: 13:50:25:10:A5:B5:0D:59:BF:78:23:CB:E5:96:B8:8C:7B:4C:B5:4B:41:BC:21:7A:AC:7C:25:19:17:53:6E:95
SHA-1:   9F:46:D8:CD:77:AE:FE:F2:63:89:C7:5C:B4:B7:5F:29:18:C5:1C:39
DN:      CN=Norypt Protect, OU=Mobile, O=Norypt, L=Internet, ST=Internet, C=XX
```

The same value is hard-coded in `SelfVerification.kt`, so a release-signed APK whose certificate does not match refuses to launch.

It is published in three independent places, which must agree:

1. This README.
2. [norypt.com/protect](https://norypt.com/protect), alongside each release.
3. The [release notes](https://github.com/norypt-website/norypt-protect/releases) for each tag.

**If any two sources disagree, do not install.** Report it through [SECURITY.md](SECURITY.md).

To check the binary already on your phone, open Norypt Protect → **Protect** → **Trust report**. The fingerprint shown is read from `PackageManager` against the running APK.

---

## Build from source

### Reproducible build

```bash
docker build -t norypt-protect-builder .
docker run --rm -v "$(pwd):/workspace" norypt-protect-builder \
  ./gradlew :app:assembleRelease
```

The output at `app/build/outputs/apk/release/app-release.apk` is byte-for-byte identical to the shipped build. See [docs/reproducible-build.md](docs/reproducible-build.md).

### Prerequisites

- **JDK 17.** The JetBrains Runtime bundled with Android Studio works, as does Adoptium Temurin. Set `JAVA_HOME` to the JDK root.
- **Android SDK** with `build-tools;35.0.0` and `platform-tools`. Set `ANDROID_HOME`, or `sdk.dir` in `local.properties`.
- Kotlin, Gradle, AGP, and Compose versions are pinned in `gradle/libs.versions.toml`. The wrapper fetches the rest. No proprietary tooling is required.

### Debug build

```bash
export JAVA_HOME=/path/to/jdk17
./gradlew :app:assembleDebug
adb install app/build/outputs/apk/debug/app-debug.apk
```

Debug builds use the Android debug keystore, install as `com.norypt.protect.debug`, and bypass the signing-certificate pin.

### Signed release build

Release signing uses a PKCS#12 keystore (RSA 4096, SHA256withRSA). **The keystore is never committed.** Gradle reads its location and password from a top-level `keystore.properties`, which is excluded by [`.gitignore`](.gitignore).

```bash
cp keystore.properties.example keystore.properties
$EDITOR keystore.properties          # set keyAlias, storeFile, passwords
./gradlew :app:assembleRelease
apksigner verify --print-certs app/build/outputs/apk/release/app-release.apk
```

> **Losing the release keystore ends the project's ability to ship updates.** Android requires the same signing key for every update to an installed application, and the planned F-Droid listing pins the same fingerprint as the project's identity. Back up the keystore and its password to two physically separate locations.

---

## Threat model

**In scope.** The application is designed to reduce data exposure in these situations:

- Physical seizure of a powered-on device.
- Forensic imaging over USB while the device is locked (`A9`).
- Safe-mode bypass attempts (Tier 2).
- Brute-force unlock attempts (`A11`, `B1`).
- Coerced unlock, via the duress threshold (Tier 2).
- An adversary attempting to uninstall the application (Tier 2).
- Prolonged unattended seizure with battery drain (`C4`).
- Observation of the application's own configuration by someone holding the unlocked phone.
- A repackaged or tampered binary, via launch-time signature verification.
- A phone handled while out of its owner's hands: the tamper timeline records what Android exposes about boots, unlocks, USB, SIM and biometric changes, so the owner can tell afterwards.
- A phone pulled from the owner's hand while unlocked (anti-snatch lock).
- A locked phone that is never unlocked again by its owner (`C6`).
- A locked phone forced off with a held button, the only way left to turn it off with the power menu blocked (`C9`, at the next start).

**Out of scope.** The application does not defend against:

- An adversary with root access or an unlocked bootloader on the same device. The tamper timeline in particular cannot see bootloader- or firmware-level access; use hardware attestation for that.
- Hardware attacks such as chip-off, cold-boot memory recovery, or JTAG.
- Voluntary disclosure of the App PIN.
- Recovery of data already copied off the device before the wipe.
- Anything after a successful wipe. There is nothing left to protect.

Full-disk encryption remains the primary protection on modern Android. Norypt Protect complements it; it does not replace it.

---

## Project documentation

| Document | Purpose |
|---|---|
| [SECURITY.md](SECURITY.md) | Vulnerability reporting, abuse reporting, and removal instructions |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to propose changes, and what will not be accepted |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Contributor Covenant 2.1 |
| [docs/reproducible-build.md](docs/reproducible-build.md) | Reproducing the shipped APK |
| [docs/smoke-test-wipedata.md](docs/smoke-test-wipedata.md) | Destructive-path test procedure |
| [provisioning/INSTALL.md](provisioning/INSTALL.md) | Step-by-step guided install |

---

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first — it sets out the review standards and the changes that will be declined, notably anything that adds a network permission or any form of remote control.

Participation is governed by the [Code of Conduct](CODE_OF_CONDUCT.md).

---

## License

GPL-3.0-or-later. See [LICENSE](LICENSE). This edition is free software, with no subscription or in-app purchase. Norypt Protect Pro is a separate paid edition under its own licence.

This program is distributed in the hope that it will be useful, but **without any warranty**; without even the implied warranty of merchantability or fitness for a particular purpose.

---

## Contact

Norypt builds privacy-focused hardware and software, including phones, routers, device management, and Norypt Protect.

| | |
|---|---|
| Website | [norypt.com](https://norypt.com) |
| Product page | [norypt.com/protect](https://norypt.com/protect) |
| Security and abuse reports | [SECURITY.md](SECURITY.md) |
| Bugs and feature requests | [GitHub Issues](https://github.com/norypt-website/norypt-protect/issues) |
| General contact | [norypt@proton.me](mailto:norypt@proton.me) |
