# Save GB-1000Y (Uhale F10, 20260715 build): ADB, fastboot and firmware dump

Record of one **Save GB-1000Y** frame (Android model `F10`, Uhale app) on a Linux host (Ubuntu,
platform-tools 34.0.5) in November 2026.

Its device string and platform match the [Uhale HSB / F10](uhale-hsb-f10.md) record, but this
earlier build reports Android model `F10` and has a much shorter way in: the PC transfer screen
offers a **Connect as** dialog, and choosing **Media device (MTP)** brings up the ADB
authorization prompt immediately. ADB also comes up on its own during every boot, before the app
starts, and fastboot is reachable from that session.

The resulting shell is **uid 0 without running `su`**. A `/system` remount was tested, and all
partitions except `userdata` and `cache` were dumped and hash-verified.

## Match the unit first

| Field | Observed value |
| --- | --- |
| Sold as | **Save GB-1000Y** (box) |
| Bought at | Allegro.pl (Poland), "Save" brand store |
| Android model / name | `F10` / `F10` |
| Device / hardware | `f10_v11_bl_f10_tbd_wifi_1280x800_37v_1v8` |
| Board / platform | `sp7731gea` (SC7731G, 4× Cortex-A7) / `sc8830` |
| Firmware | `F10_V1.01_20260715_172101` |
| Build | ID `MRA58K`, flavor `…-userdebug`, tags `test-keys`, `ro.build.type=user`, `ro.debuggable=1` |
| Android / SDK / ABI | `6.0.1` / `23` / `armeabi-v7a` |
| Uhale | `FSTR - 5.1.5`, version code `5010500`, `com.zeasn.frame`, `/system/app/Uhale` |
| Existing WebView | `107.0.5304.36` (version code `530403610`), the only WebView provider on the unit |
| WebView APK | `/system/app/webview/webview.apk`, 83,652,745 bytes, MD5 `31e593367c6192ab79749540b33122d7` |
| Display | `800×1280`, density `160`, panel id `ID9365` |
| RAM / storage | ~950 MB / 16 GB eMMC (`mmcblk0`, 14.5 GiB) |
| Before the MTP dialog (Android up) | No USB function: the host does not see the frame at all |
| Working USB | Host sees `1782:4012`; gadget `1782:4012`, functions `ptp,ffs,gser`, `sys.usb.config=ptp,adb` |
| Boot-time USB | `1782:4012` + ADB → `1782:4011` (no ADB) → `1782:4002` + ADB, then off once Uhale starts |
| Cable | **USB-A to USB-C works.** USB-C to USB-C shows `Disconnected` on the PC transfer screen |

This is a different build from the [HSB / F10](uhale-hsb-f10.md) unit, which reports Android model
`HSB`, firmware `F10_V1.01_20260826_195506` and USB `1782:4011`, and needed the AOA keyboard route.
Check the model string, firmware and USB ID before reusing either procedure.

## Ports and cable

The frame has a single **USB-C** socket, a microSD slot, a DC barrel jack, a reset microswitch and
the power button. There is no USB-A host port and no separate PC-transfer connector. The frame also
runs from USB power alone; the DC adapter is not required. Holding the reset microswitch cuts power
rather than producing a key event, so it is not a recovery key.

Use the **USB-A to USB-C** data cable. On the PC-transfer screen, a USB-C to USB-C cable stayed
`Disconnected`, which matches the cable note on nearly every USB-C frame in the
[device index](devices.md). With Android already up, the cable alone is not enough: the frame
exposes no USB interface until the MTP choice below is confirmed, so two earlier plug-in attempts on
the running frame produced nothing in `lsusb`. The boot sequence is different and exposes USB by
itself; see [Recovery and reflash routes](#recovery-and-reflash-routes).

## Entry route

1. Power the frame from its DC adapter.
2. On the frame, tap the **cog icon → Manage photos** in the sidebar → **PC transfer**.
3. Connect the USB-A to USB-C data cable between the frame and a USB-A port on the host.
4. In the **Connect as** dialog, select **Media device (MTP)**. Ticking **Remember** keeps that
   choice across a power cycle; see [After a reboot](#after-a-reboot).
5. The host shows the RSA debugging prompt immediately. Accept it, then check `adb devices`.

After acceptance:

```sh
adb shell id
# uid=0(root) gid=0(root) … context=u:r:su:s0
```

Observations about this step:

- The option is labelled **Media device (MTP)**, but on this route the gadget is **PTP**.
  `sys.usb.config` reads `ptp,adb`, `functions` reads `ptp,ffs,gser`, and the host enumerates
  interface 0 as class 6, subclass 1, protocol 1 (Still Image Capture, PTP), then mounts it through
  gphoto2 as a camera. The **MTP** label is wrong for the PC transfer route.
- `ro.adb.secure` is `1` and the host key was written to `/data/misc/adb/adb_keys`. Trust survived a
  power cycle: see [After a reboot](#after-a-reboot).
- `adb shell` is already root; `su` is not needed for the first shell. A Chainfire SuperSU
  `daemonsu` binary and its init service are also present (see below).

Before ADB is up, check the link from the two ends you can still see:

- **On the frame:** the PC transfer screen should stop showing `Disconnected`.
- **On the host:** `lsusb` should list `1782:4012`, and `adb devices` should show the unit as
  `unauthorized` (prompt pending) or `device`.
- **If `adb devices` is empty**, the frame did not switch USB function: return to PC transfer,
  re-open **Connect as**, confirm **Media device (MTP)**, and check that the cable is USB-A to
  USB-C. Re-plugging or `adb kill-server` is safe to try at this point.
- **If it shows `unauthorized`**, accept the RSA prompt on the frame. `adb shell` will not work
  until that has been done.

Once `adb devices` reports `device`, `getprop` can record the gadget state. This is a record, not a
diagnostic: it is only readable through the working connection, and it is useful here because of
the MTP/PTP label mismatch noted above.

```sh
adb shell getprop sys.usb.config      # ptp,adb on this unit
```

### After a reboot

A power cycle runs through three USB identities before Android settles:

| Time from power-on | USB ID | ADB |
| --- | --- | --- |
| ~10–25 s | `1782:4012` | yes, root |
| ~25–40 s | `1782:4011` | no |
| ~42 s | `1782:4002` (`mtp,adb`) | yes |
| once Uhale starts | none | none |

Measured with a 1 s `lsusb` watcher: `4012` for about 13 s, `4011` for about 12 s, `4002` from about
42 s uptime. The first session is gone by the time the app is up; an earlier check that saw nothing
at all was taken after that window. Restarting Uhale reproduces the teardown: `PreBootResultActivity`
at 20:08:43, USB gone at 20:08:54. So the frame does not need PC transfer for its first ADB
session, but the app turns USB off when it starts.

Opening **cog → Manage photos → PC transfer** remains the reliable route at any time: it brings up
`1782:4012`, `ptp,adb`, and no new RSA prompt (the key in `/data/misc/adb/adb_keys` survives
reboots). The **Connect as** dialog came up with **Media device (MTP)** already selected because
**Remember** had been ticked; with **Remember** unticked the mode choice has to be made again
(untested). Both `sys.usb.config` and `persist.sys.usb.config` read `ptp,adb`; the boot sequence
applies that value briefly, but once Android is up the transfer screen is what sets it.

Leaving the screen sets `sys.usb.config=none`; with the cable still connected and the frame still
answering on 17802/tcp, `lsusb` showed no `1782:4012` and `adb devices` was empty. The screen warns
before disconnecting when files were modified.

### Waking the screen

A screen-off/on cycle with the cable connected can bring USB back without PC transfer. One observed
sequence, local times in one session:

```
20:01:42 UsbDeviceManager: setCurrentFunctions(none)
20:01:53 action = android.intent.action.SCREEN_OFF
20:02:00 action = android.intent.action.USER_PRESENT
20:02:00 UsbDeviceManager: setCurrentFunctions(mtp)      → mtp,adb
20:02:01 START com.android.settings/com.sprd.settings.SprdUsbSettings
```

This is system software (`UsbDeviceManager` and the Settings USB dialog), not Uhale, and it yields
real MTP (`1782:4002`, mounted as a media device) rather than PTP. It is opportunistic, not
reliable: it worked when the framework itself had disabled USB. After USB was disabled without a
`UsbDeviceManager` call (20:08:54, while Uhale was restarting), a later `USER_PRESENT` at 20:17:32
was logged but no functions were re-applied, and ADB stayed down until PC transfer was opened.

### If the Uhale app breaks

The screen is only a switch. `init.sc8830.usb.rc` in the boot ramdisk does the work through property
triggers: `sys.usb.config=ptp,adb` writes the gadget functions, enables the controller and runs
`start adbd`; `sys.usb.config=none` runs `stop adbd` and disables the controller. Uhale sets them
from the transfer screen, the framework also sets them on wake, and leaving PC transfer sets
`none`.

Given any shell the way back is one command:

```sh
setprop sys.usb.config ptp,adb
```

Without Uhale, the boot ramdisk still provides the first session: `1782:4012` with root ADB appears
during every boot before the app starts (see [After a reboot](#after-a-reboot)). From that window:

```sh
adb wait-for-device shell 'reboot bootloader'
```

lands in `18d1:0fff` fastboot, which can flash the partitions from the dump. That is the
app-independent route; it comes from the boot ramdisk, not `/system` or Uhale.

Two optional hedges:

- **Boot hook.** `/system/bin/install-recovery.sh` runs as root at boot (init service
  `flash_recovery`, `oneshot`) to start `daemonsu`; a `setprop sys.usb.config ptp,adb` line there
  would enable USB at boot without the app. Not done: it writes `/system`, and the app's normal
  startup may turn USB off again later.
- **Network ADB.** `adbd` knows `service.adb.tcp.port` and `persist.adb.tcp.port`, but it is only
  started by the USB trigger and `sys.usb.config=none` stops it, so a port setting alone does not
  survive a boot.

Recovery has its own adbd but is not usable as-is; see [Recovery](#recovery).

### Putting photos on the frame

The PC transfer screen states the workflow itself:

> 1. Connect the photo frame to your PC with a USB cable.
> 2. Find the "F10" device on your PC.
> 3. Drag and drop the desired photos and videos into the "DCIM" folder.
> 4. Eject the photo frame safely after the transfer is complete.

That works even though the mode is PTP, not MTP. With the camera mount from gphoto2, copying a PNG
into `DCIM` made the **Photo** count on the frame go from `0` to `1 (106.07KB)` within a second or
two, and deleting the same file returned it to `0`. Upload and delete both work over this mount;
the frame is watching `DCIM` rather than being pushed to.

- The screen groups what it sees into **Photo**, **Video** and **Unsupported files**. Only a PNG was
  tested; the video and unsupported buckets were not.
- Because `adb shell` is root, `adb push photo.jpg /sdcard/DCIM/` is an equivalent route that skips
  the camera mount entirely. Both end up in the same watched folder.
- The frame is `F10` on the host (`gphoto2://…Spreadtrum…`), not a removable disk, so a file manager
  that cannot handle PTP cameras will not show it.

## Recovery and reflash routes

The chain that works without Uhale:

```
boot → 1782:4012 (root adb, ~13 s) → adb reboot bootloader → 18d1:0fff fastboot
```

Run `adb wait-for-device shell 'reboot bootloader'` while the frame boots, or `adb reboot
bootloader` from an established session; `fastboot devices` then lists it as `fastboot Data`. The
early session was confirmed to answer `adb reboot recovery` on this unit.

### Fastboot

- USB ID is `18d1:0fff`, product string `fastboot Gadget`, at high speed.
- `fastboot getvar all`, `product`, `serialno`, `unlocked` and `partition-size:*` all return empty.
  The bootloader does not publish variables.
- `fastboot flash misc p22-misc.img` returned `Sending ... OKAY` and `Writing ... OKAY`. That image
  was the partition's own zeroed dump, so nothing changed; the point is that writes are accepted
  without an unlock step.
- `fastboot reboot recovery` prints "Rebooting into recovery" but performs a normal reboot. It is
  not a recovery trigger.
- Full-partition flashing (`boot`, `system`, `recovery`) was not attempted. With no size query,
  keep every image within its partition; `recovery` is 18,874,368 B and the next partition is
  `misc`.

### Recovery

`adb reboot recovery` from either ADB session boots the stock recovery:

- USB ID `1782:5d06`; the recovery ramdisk's init sets `iProduct` to `Spreadtrum Phone`, and adbd
  is running.
- `adb devices` reports `unauthorized`. Recovery reads keys from `/adb_keys` (ramdisk) and
  `/data/misc/adb/adb_keys`, but normal recovery never mounts `/data`: its `init.rc` calls
  `mount_all` only in `on cali` and `on factorytest`.
- The UI is the stock one: `Android Recovery / 4G/sp7731g_… / Use volume up/down and power.` The
  frame has no volume keys; a short power press selects the highlighted **Reboot system now**. The
  menu cannot be navigated.
- It is therefore not an entry route by itself. It becomes usable by rebuilding the recovery
  ramdisk with the host public key as `/adb_keys` (or `ro.adb.secure=0`) and writing it to
  `mmcblk0p21`, either with `fastboot flash recovery` or `dd`. Not done.

### Download mode (`1782:4d00`)

Holding **power** while plugging USB makes `1782:4d00` appear for **under a second**; holding the
button does not extend it. Descriptors:

```
bDeviceClass 255, bInterfaceClass 255
EP 0x85 IN / 0x06 OUT (bulk, 512-byte packets)
bcdDevice 24.27, iManufacturer "spreadtrum with dwc_otg"
iProduct "Gadget Serial", iConfiguration "Generic Serial config"
```

`boot1` contains `adl_cmd_handler`, `autoloader_mode`, `dl_cmd_handler`, `start register adl cmd`
and `two roles:dloader and cboot`, so this is **LK's autoloader/dloader**, not the SoC BootROM. The
0x7E stall below matches the ADL path, not the BSL protocol `spd_dump` implements:

- vendor control request `0x21/0x22/0x601` returns success and enables the bulk endpoints;
- a 32-byte `0x7E` burst is accepted but the IN endpoint stalls (`LIBUSB_ERROR_IO`);
- sending without the control request times out; `0xAE ×4` gets no reply.

With the <1 s window, no PAC/FDL files and no ADL client on the host, this is a dead end.
ResearchDownload or an ADL implementation would be needed; `spd_dump` cannot drive it.

### Flashing safety

- **No dm-verity and no verified boot.** `/system` is in fstab as `ext4 ro,barrier=1 wait` (no
  `verify`), the kernel cmdline is only `console=ttyS1,115200n8`, the ramdisks carry no verity
  properties, and the 46 MB after the ext4 filesystem in `p17-system.img` is almost entirely zero
  (about 20 KB nonzero) with no hash tree or verity footer. Fastboot accepted a write with no
  unlock.
- The local dump holds byte-verified `boot`, `system`, `recovery` and `misc` images to restore.
- **Adups FOTA can overwrite `/system`** (and probably `recovery`), so an update can undo changes.
- No large write was attempted. If flashing `system` or another long partition, prefer the DC
  adapter or a powered hub rather than bus power alone.
- Do not write `misc` blindly: it carries the bootloader message, including `boot-recovery`.
- `userdata` is not in the dump; wiping or restoring it is separate.

## What the shell gives you

| Check | Value |
| --- | --- |
| `id` | `uid=0(root)`, SELinux context `u:r:su:s0` |
| `getenforce` | `Permissive` |
| `ro.debuggable` / `ro.build.tags` | `1` / `test-keys` |
| Shipped `su` | Koush Superuser v16 (`su -v` → `16 com.koushikdutta.superuser`), `/system/xbin/su`, MD5 `13fe01ae40c2245840558bf266ef7359` |
| Shipped `daemonsu` | Chainfire SuperSU binary (`eu.chainfire.supersu`), `/system/xbin/daemonsu`, MD5 `7893ec44f6725e3969081d5d0163dd1f`; init service `daemonsu --auto-daemon` |
| `srtd` | Spreadtrum root server, `/system/xbin/srtd`, MD5 `083cae06dbb091bfaf27a8f5510c6c06`; its init service runs it as root and listens on `/dev/socket/srtserver` (mode `0777`) |
| `srtsu` | The client for that server, `/system/xbin/srtsu`, MD5 `6e51cdb6723bb95fef7dff1277a7639d`; it authorises callers by package name (`com.sprd.srt` / `com.sprdsrt`) |
| Root manager apps | none installed: `com.koushikdutta.superuser`, `eu.chainfire.supersu` and `com.sprd.srt` are all absent, with no data directory or policy database. The `srtd`/`srtsu` binaries are present, but the app that `srtsu` expects is not |
| `/system` | ext4, remountable read-write (test file created and removed; nothing left behind) |
| `/data` free | 12.9 GB of 13.1 GB |
| Disk encryption | none (`ro.crypto.state=unencrypted`) |

### The shipped root is unmanaged

The binaries are in the stock read-only `/system` image (mtimes 2026-07-13 for `su` and 2026-06-30
for `daemonsu`, both before the 2026-07-15 build date), and nothing was written to them in this
session. They are not a matched upstream set, though: `su` is Koush Superuser v16 while `daemonsu`
is a Chainfire SuperSU binary, and none of the matching manager apps is installed. There is no
`/system/etc/superuser` file, no `/data/data/com.koushikdutta.superuser/databases/su.sqlite`, and no
`eu.chainfire.supersu` data directory.

The practical effect was measured, not assumed. From a normal app identity:

```sh
runcon u:r:untrusted_app:s0 busybox setuidgid 10000 /system/xbin/su -c id
# uid=0(root) gid=0(root) … context=u:r:install_recovery:s0
```

The request was granted immediately, with no prompt. A real app would not have `runcon`, but the
`su` binary only needs its caller's UID; the command above reproduces a `u:r:untrusted_app:s0`
process at UID 10000. SELinux is permissive on this build, so there is no second gate. **Treat any
installed app on this frame as able to become root.**

`daemonsu` is started by init (`service daemonsu /system/xbin/daemonsu --auto-daemon`) and its
service state read `restarting`.

Spreadtrum's `srtd` is a separate root service, not a Superuser component. `/init.sc8830.rc` starts
it as `service srtd /system/xbin/srtd` with `user root` and a `socket srtserver stream 0777 system
system`, and it was running as `root`. Its client `srtsu` is also present, but it authorises callers
by package name (`com.sprd.srt` / `com.sprdsrt`) and that app is not installed, so the daemon is
running without its intended on-device client.

No signature or vendor manifest was found to authenticate these binaries against upstream; the
hashes above identify this build only.

### Partition map

`/dev/block/by-name` does not exist; the symlinks live under
`/dev/block/platform/sdio_emmc/by-name/`.

| Partition | Block device | Size |
| --- | --- | --- |
| `prodnv` | `mmcblk0p1` | 5 MiB |
| `miscdata` | `mmcblk0p2` | 1 MiB |
| `wmodem` | `mmcblk0p3` | 15 MiB |
| `wdsp` | `mmcblk0p4` | 2 MiB |
| `wfixnv1` / `wfixnv2` | `mmcblk0p5` / `p6` | 1 MiB each |
| `wruntimenv1` / `wruntimenv2` | `mmcblk0p7` / `p8` | 1 MiB each |
| `wcnmodem` | `mmcblk0p9` | 1 MiB |
| `wcnfixnv1` / `wcnfixnv2` | `mmcblk0p10` / `p11` | 1 MiB each |
| `wcnruntimenv1` / `wcnruntimenv2` | `mmcblk0p12` / `p13` | 1 MiB each |
| `logo` | `mmcblk0p14` | 1 MiB |
| `fbootlogo` | `mmcblk0p15` | 1 MiB |
| `boot` | `mmcblk0p16` | 19 MiB |
| `system` | `mmcblk0p17` | 1.0 GiB (`/system` 974 MB, 871 MB used) |
| `persist` | `mmcblk0p18` | 2 MiB |
| `sysinfo` | `mmcblk0p19` | 6 MiB |
| `cache` | `mmcblk0p20` | 150 MiB |
| `recovery` | `mmcblk0p21` | 18 MiB |
| `misc` | `mmcblk0p22` | 1 MiB |
| `userdata` | `mmcblk0p23` | 13.3 GiB |

### Imaging the partitions

A partition can be read straight to the host:

```sh
adb exec-out 'cat /dev/block/platform/sdio_emmc/by-name/system' > p17-system.img
```

Check the byte count against `#blocks * 1024` in `/proc/partitions`, then check the image's
SHA-256 against a fresh on-device `busybox sha256sum` of the same device.

**`/system` is not stable while `daemonsu` is running.** `daemonsu:mount:master` remounts it
several times a minute (`EXT4-fs (mmcblk0p17): re-mounted`), and consecutive reads of the block
device returned a different hash every time. Stopping the init service and killing the
`daemonsu:mount:master` and `daemonsu:master` processes made the partition static; `start daemonsu`
brought them back. `prodnv` is similar: it changed twice in one session before settling, so verify
any copy against a second read instead of trusting the first.

The dump taken from this unit is local only: `userdata` and `cache` were left out (private data and
non-ROM), and `rom/` is excluded through `.git/info/exclude` rather than `.gitignore`, so the rule
stays local to one clone.

## Things to know before relying on it

- **Any app can become root without a prompt** on this build; see [above](#the-shipped-root-is-unmanaged).
  There is no Superuser or SuperSU manager to approve or deny requests.
- **Uhale owns the USB switch once Android is up.** It turns USB off when it starts and when PC
  transfer is left, so a crash loop can keep knocking ADB down. The boot ramdisk still exposes root
  ADB at `1782:4012` for about 13 s each boot, before the app; that is the independent way in. See
  [Recovery and reflash routes](#recovery-and-reflash-routes).
- **A root service listens on a world-writable socket.** `srtd` runs as `root` and its
  `/dev/socket/srtserver` is mode `0777`, so any local process can connect. The protocol was not
  exercised, so this is recorded as an attack surface, not a demonstrated escalation.
- **Adups FOTA ships as the updater**: `com.adups.fota` 5.28 at `/system/app/FotaUpdate`, with
  `ro.fota.oem=incartech-SC7731G`. See [vendor updates](app-updates.md) before letting it online
  unattended.
- **The Uhale app listens on the LAN.** `com.zeasn.frame` holds listeners on **all interfaces** at
  **17802/tcp** (plain, 4-byte length-prefixed, banner `LAN/1.1`) and **17803/tcp** (TLS 1.2 with a
  self-signed `CN=lan-server` certificate). The same process also held outbound TLS connections to
  port 8883 (the usual MQTT-over-TLS port) and port 443. Neither the protocol nor the remote
  service was identified.
- **Android is out of date**: security patch level `2016-05-01`, no disk encryption,
  `ro.config.low_ram=true`.
- Factory and test packages are still installed: `com.sprd.validationtools`,
  `com.sprd.aganisttest`, `com.DeviceTest`, `com.spreadst.validdate`, `se.nena.nenamark2`.
- A log-in shell on the LAN is not enabled by this route: TCP 5555 was closed before and after.

## Not done

- No partition contents were changed: `fastboot flash misc` wrote the partition's own zeroed dump
  back as a write test. The local dump (everything except `userdata` and `cache`) is described under
  [Imaging the partitions](#imaging-the-partitions); this is still an access record, not a recovery
  or flashing procedure.
- Fastboot writing was proven only with `misc`; `boot`, `system` and `recovery` were not flashed.
  Recovery adbd was not authorized and no recovery image was rebuilt. The boot hook in
  `install-recovery.sh` was not installed.
- The AOA keyboard route from the [HSB / F10](uhale-hsb-f10.md) write-up and ADB over Wi-Fi were
  not tried.
- The only hardware entry found is LK's `1782:4d00` autoloader, which lasts under a second and
  speaks ADL; it was not usable with `spd_dump`. Opening the frame to reach the keypad pads or UART
  was not attempted.
- The 17802/17803 protocol is an open question, not a conclusion.
- Whether `su` behaves the same with SELinux enforcing was not tested; only this build's
  permissive state was observed.
