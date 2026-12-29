# Read Google Pixel Info in ADB & Fastboot Mode

Safe, **read-only** commands to identify a Google Pixel you own or are authorised to service: exact model, codename, build number, security patch, bootloader and baseband versions, slot and lock state. Nothing here flashes, unlocks, wipes or changes the phone.

> ⚠️ Never share your serial number or IMEI publicly (screenshots, forums, GitHub issues). Keep them private.

## 1) ADB mode (phone on, USB debugging authorised)

Enable Developer options → USB debugging, connect by USB, accept the prompt on the phone.

```bash
adb devices
adb shell getprop ro.product.model        # e.g. Pixel 8 Pro
adb shell getprop ro.product.device       # codename, e.g. husky
adb shell getprop ro.build.fingerprint    # full build fingerprint
adb shell getprop ro.build.id             # build number
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.security_patch
adb shell getprop ro.boot.slot_suffix     # _a or _b
adb shell getprop ro.boot.flash.locked    # 1 = bootloader locked
adb shell getprop ro.boot.verifiedbootstate
adb shell dumpsys battery                 # level, health, temperature
```

One-line summary:

```bash
adb shell "getprop ro.product.model; getprop ro.product.device; getprop ro.build.id; getprop ro.build.version.security_patch"
```

## 2) Fastboot mode (bootloader)

Power off, then hold **Power + Volume Down**. Connect by USB.

```bash
fastboot devices
fastboot getvar product            # codename, e.g. husky
fastboot getvar variant
fastboot getvar version-bootloader
fastboot getvar version-baseband
fastboot getvar current-slot
fastboot getvar unlocked           # yes / no
fastboot getvar secure
fastboot getvar all                # everything (contains serial — keep private)
```

Exit without changes:

```bash
fastboot reboot
```

## Which mode tells you what?

| Info | ADB | Fastboot |
|---|---|---|
| Model + codename | ✅ | ✅ codename |
| Build + security patch | ✅ | ❌ |
| Bootloader / baseband version | partial | ✅ |
| Lock state / slot | ✅ | ✅ |
| Battery health | ✅ | ❌ |
| Works when Android won't boot | ❌ | ✅ |

## Identify the codename

Type the codename (`husky`, `tokay`, `frankel`…) in the free identifier:
https://hashsl3.github.io/pixel-codename-identifier/

## Rules

- Read-only only. Do not flash another model's image — codenames are not interchangeable.
- `fastboot flashing unlock` wipes the phone and is **not** covered here.
- Confirm model + codename + build together before downloading any firmware or parts.

Free tools & GSM services: https://frpadb.com · https://abdoserver.com

MIT License.
