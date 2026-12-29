# panvk-faux123-driver-ace

> **Also from the same developer, free:**
> - Is this driver faster than your stock one on *your* device? [FauxVkTest](https://play.google.com/store/apps/details?id=com.faux.vktest&referrer=utm_source%3Dgithub%26utm_medium%3Dbanner%26utm_campaign%3Dpanvk-faux123-driver-ace) checks it in a few minutes.
> - Want a live wallpaper that shows your battery and temperature? [Try FauxWall](https://fauxwall.canonspike.com/beta/) (free test on Google Play, three steps).
> - Want control over your handheld's fan? [Download FauxCooling](https://github.com/faux123/fauxcooling-public/releases/latest/download/FauxCooling.apk).
> - Want to know which handheld has which game? [RomRoster](https://play.google.com/store/apps/details?id=com.faux123.romroster&referrer=utm_source%3Dgithub%26utm_medium%3Dbanner%26utm_campaign%3Dpanvk-faux123-driver-ace). Rooted? [FauxClockNG](https://github.com/faux123/fauxclock-public/releases/latest/download/FauxClockNG.apk) sets CPU and GPU limits per game.
>
> Questions and release news: [r/faux123](https://www.reddit.com/r/faux123/) or the [FauxApps Discord](https://discord.gg/ceyPguKNbu).

Mesa **PanVK**, the open source Vulkan driver for Arm Mali GPUs, built for
Android and packaged for [AdrenoTools](https://github.com/bylaws/libadrenotools)
style driver loading on the **GameForce Ace** (Mali-G610). The driver itself
needs no root.

The driver talks to the `mali_kbase` kernel driver that already ships on the
device, so there is no kernel to flash, and the system driver stays in place.
The stock driver on this device offers Vulkan 1.3. This build reports Vulkan 1.4
and adds features the stock driver lacks, such as geometry and tessellation
shaders, transform feedback, and BC texture formats. The version number is what
the driver reports. It is not a claim that every Vulkan 1.4 feature is there:
see [What works and what does not](#what-works-and-what-does-not).

I apply fixes that are not in the base I build from, and I verify every one of
them on my own hardware before I release it. Each release lists what it changes.

**This is an early, experimental driver. It is not conformant, it is somewhat
slower than the stock driver, and one game has been started on this exact build.**

**Bug reports and questions are welcome.** See [Getting help](#getting-help).

**Everything here is verified on one device: my GameForce Ace, Mali-G610 MC4.**
It is built for that device's kernel driver and I can make no promises anywhere
else. See [Other devices](#other-devices-not-tested-no-guarantees).

Grab the latest `.adpkg.zip` from [Releases](../../releases) and import it in an
app whose driver picker accepts a PanVK package on Mali.

## One driver for all four devices

Starting with v1.0.0, this repository and my other three PanVK repositories ship
the same driver: one `libvulkan_panfrost.so`, built from one source tree, for the
[GameForce Ace](https://github.com/faux123/panvk-faux123-driver-ace) (Mali-G610), [Pixel 7](https://github.com/faux123/panvk-faux123-driver-pixel7) (Mali-G710), [Retroid Pocket 4 Pro](https://github.com/faux123/panvk-faux123-driver-rp4pro) (Mali-G77), and [RG556](https://github.com/faux123/panvk-faux123-driver-rg556) (Mali-G57). When the driver starts, it reads the GPU, the chip, and the kernel
driver, and turns on only the fixes that device needs.

Going forward:

- All four repositories ship the identical package,
  `panvk_faux123_<version>.adpkg.zip`: the same name and the same bytes. Releases
  before v1.0.0 keep their old device names.
- Every release comes out in all four repositories at the same time, with the
  same version number and the same library inside.
- A fix found on one device reaches the other three in the next release.
- I test each release on all four of my devices before it goes out. Other Mali
  devices are still untested: see [Other devices](#other-devices-not-tested-no-guarantees).

The "What I added" and "How it was tested" sections below are the history of
this device's earlier builds. Every fix listed there is carried into v1.0.1 and later,
either as my patch or as the equivalent change that is now in the base.

## Test it on your device

- **FauxVkTest** (free, Google Play): compare this driver against your stock driver on your own device. https://play.google.com/store/apps/details?id=com.faux.vktest&referrer=utm_source%3Dgithub%26utm_campaign%3Dpanvk-faux123-driver-ace What it checks, in a 6-minute video: https://www.youtube.com/watch?v=CpEBlNcZmwo
- **All faux123 drivers** (Turnip for Adreno, PanVK for Mali), and every graphics chip each one has run on, in ten languages: https://canonspike.com/drivers/
- **FauxVkDB**: see how other devices score with stock and custom drivers. https://fauxvkdb.canonspike.com/
- **More apps from the same developer** (FauxClockNG, FauxCooling, RomRoster, Net SD card, and more): https://fauxapps.canonspike.com/
- **FauxApps Discord**: driver release news, questions, and results from other players. https://discord.gg/ceyPguKNbu
- **r/faux123** (Reddit): release posts, game reports, test results, and help (use the **PanVK help** flair). https://www.reddit.com/r/faux123/

---

## Where the driver comes from

Nothing here is a repackaged binary from somewhere else. It is built from source.

| | |
|---|---|
| Source | [`gitlab.freedesktop.org/mesa/mesa`](https://gitlab.freedesktop.org/mesa/mesa), 26.3.0-devel at commit `5a07217f` |
| `mali_kbase` support | the patch series from [`zenithblue-oss/panvk-kbase-android`](https://github.com/zenithblue-oss/panvk-kbase-android), release `v0.1.0-rc4` (`5b87b74`) |
| My patches | 49 on top of that series, shared by all four devices; earlier ones are summarized under [What I added](#what-i-added) |
| Toolchain | Android NDK 27.3, meson cross build, `aarch64`, API level 29 |
| Packaging | `.adpkg.zip`: `libvulkan_panfrost.so` plus `meta.json` |

**Every release names the exact build**, in its release notes and in the
`meta.json` inside the package.

The build container, the patches, the test harnesses and a recreate guide live in
a private companion repository.

### Why the stock kernel driver and not Panthor

Upstream PanVK expects the open source Panthor kernel driver for this GPU. The
Ace ships Arm's `mali_kbase` kernel driver on a 5.10 kernel instead. Running
PanVK on top of `mali_kbase` means there is no kernel to flash to use it.

The patch series I build from was validated by its authors on a newer GPU, the
Mali-G615, and marked the Mali-G610 path as untested. The fixes below are what
the Ace needed.

### What I added

- **Hard freezes.** Earlier builds could freeze the whole device, which needed a
  reset. The kernel driver was powering the GPU off and on between frames. The
  driver now keeps the GPU awake while an app is rendering.
- The Android swapchain did not work: the driver could not read this device's
  buffer layout.
- The GPU reported a fault after about 47 seconds because of how shared buffers
  were mapped on this chip.
- BC-compressed textures showed horizontal streaks on a game's title screen. The
  Mali-G610 has BC support in hardware and the driver now uses it.
- With GameNative's own BC texture conversion left on (its default), a game
  still showed black dashes in its textures. The app writes the converted
  textures into driver memory that sat behind the processor's cache, and the
  GPU read it before the cache had written it out. Since v0.39.0 that memory
  is not cached.
- A game went black and stopped right after its menus. The driver kept the
  address of one of its own helper routines in 32 bits, and on this kernel
  driver that address needs 64. The GPU jumped to the wrong place and the kernel
  shut the app's GPU context down. Fixed in v0.19.0.
- Some games closed by themselves a minute or two after starting, at a different
  point each time. The driver set aside room for 32 entries when an app handed
  it a group of textures to draw with, but each texture with its sampler needs
  two. A group of more than 16 ran past the end and overwrote whatever was
  stored next to it. Fixed in v0.20.0.
- Direct3D 12 games did not start: the translation layer (vkd3d-proton) asks for
  two robustness features, and the driver did not report them on this chip. The
  hardware already behaves as they require, which I measured before turning them
  on. Reported since v0.36.0.
- A Direct3D 12 game lost the graphics device at its menu. The driver gave GPU
  threads with small stacks and GPU threads with large stacks the same memory
  area, so one thread could overwrite another's saved values. Each stack size
  now has its own area. Fixed in v0.36.0.
- Speed: several changes to how frames are built and presented. The largest one
  stops the driver from blocking the app while the GPU finishes each frame.
- **Blending is advertised only where the GPU's blender works** since v0.40.0,
  as Arm's driver for this GPU does. The driver used to say it could blend into
  32-bit float images, which the Mali-G610 can only do in the shader. An app
  that picks the widest float format it can blend into then drew twice the data
  per pixel that it draws on the stock driver: a 4K HDR test scene took 57.6 ms
  a frame against 33.2 ms on stock.

---

## How it was tested

Everything below was measured on **one device**: my GameForce Ace, Android 13,
Rockchip RK3588S, Mali-G610 MC4, kernel 5.10.157, `mali_kbase` g18p0. The device
is rooted. My measuring tools use root. The driver does not.

The test rig is the Khronos [Vulkan-Samples](https://github.com/KhronosGroup/Vulkan-Samples)
app, rebuilt with AdrenoTools linked in so it loads a chosen driver directly. No
Wine, no DXVK, no Box64, no emulation. One variable: the driver `.so`.

- v0.39.0 differs from v0.36.0 by the black dash fix. On v0.39.0 I started
  Giana Sisters: Twisted Dreams through GameNative-Mali with its BC conversion
  on: 11 launches are free of dashes and one stayed black from the start, which
  I have not explained. With the fix switched off, the menus show dashes.
- v0.36.0 differs from v0.20.0 by the two Direct3D 12 changes. On v0.36.0 I
  started one Windows game through GameNative-Mali three ways: Direct3D 12
  (menu, then the intro film, about 14 frames a second, 4.5 minutes each, no
  GPU fault; the same game lost the device at the menu in 20 of 20 launches
  before the fix), Direct3D 11 (menu, 15.6 frames a second), and a Direct3D 12
  test scene that draws and animates. My feature validator, now 66 checks each
  run as written and deliberately broken, gave the same table as before the
  fix: 64 proven, 2 not offered (run on the build one comment line before this
  one). Nothing else below was run again.
- v0.20.0 differs from v0.19.0 by one fix. On v0.20.0 I ran a test that hands
  the driver 32 textures with samplers (ten runs, all passed; v0.19.0 failed
  every run) and one game for four minutes. Nothing else below was run again.
- v0.19.0 differs from v0.18.0 by one fix. On v0.19.0 I ran the feature
  validator, the benchmark, and the sample launch again, and played one game.
  The soak and the comparison with the stock driver below are from v0.18.0.
- On v0.18.0, a soak of 23 runs across four scenes, about 50,000 presented
  frames, with the kernel's power settings at their defaults: every run
  finished, with no freeze and no lost device. That includes 8 long runs of the
  scene that used to freeze the device.
- My feature validator: 54 checks pass and none fail. A further 41 are features
  the driver does not offer, and 53 could not be exercised.
- I launched the samples one at a time: 51 run and 1 crashes
  (`swapchain_present_timing`). Every sample the stock driver runs also runs on
  this driver.
- The driver logged no errors in any of those sessions.

Frame times against the stock Mali driver, over the 36 samples both drivers run:
v0.18.0 takes 1.14 times as long by geometric mean. On five benchmark scenes,
in milliseconds per frame (this driver on v0.19.0):

| sample | this driver | stock |
|---|---|---|
| `compute_nbody` | 18.8 | 17.9 |
| `oit_linked_lists` | 20.2 | 20.6 |
| `subpasses` | 19.3 | 17.5 |
| `oit_depth_peeling` | 4.8 | 5.4 |
| `terrain_tessellation` | 30.0 | does not run |

So this is not a speed upgrade today, though it is close on these scenes. What it
offers is features: the stock driver cannot run the tessellation scene at all.

## Other devices: not tested, no guarantees

I own one GameForce Ace. Nothing here has been run on anything else. That
includes other RK3588 and RK3588S devices and other Mali-G610 devices.

Concretely, on any other device:

- The driver may not load at all. Each vendor's `mali_kbase` differs, and so
  does each device's display buffer handling.
- Every fix I ship was written for the hardware I have. On a different device it
  may be unnecessary, and it may not be harmless. That applies most to the
  freeze fix, which depends on how this device's kernel manages GPU power.
- Nothing on this page was measured on that hardware, so none of the numbers
  apply to it.
- I will not look into problems on hardware I do not own.

Use it if you want to, but that is the honest state of it, and you are on your
own with it.

The same driver is released for each device I own, each in its own repository: [Pixel 7](https://github.com/faux123/panvk-faux123-driver-pixel7) (Mali-G710), [Retroid Pocket 4 Pro](https://github.com/faux123/panvk-faux123-driver-rp4pro) (Mali-G77), and [RG556](https://github.com/faux123/panvk-faux123-driver-rg556) (Mali-G57).

## Video guides

- What a custom GPU driver does, with Turnip and PanVK numbers (7 min): https://youtu.be/6cUdptiC218

## Installing

**Read this first: you need an app that can load it.** Most driver pickers
were written for Adreno and refuse or ignore a Mali package.
Upstream [GameNative](https://github.com/utkarshdalal/GameNative/releases) (1.4.3 and newer)
can import it natively: open **Driver Manager**, import the zip, then select it for a game
under **Graphics**. See [PanVK emulator settings](https://canonspike.com/drivers/settings/)
for recommended settings.

1. Download `panvk_faux123_<version>.adpkg.zip` from
   [Releases](../../releases). Do not unzip it.
2. Import it in your app's driver manager, the same way you would import a Turnip
   package on an Adreno device.
3. Select it, then restart the container or game.
4. In a Windows game container, set BC texture emulation to none. This driver
   has BC support in hardware, and the emulation path is what produced streaks.

The driver has to be loaded by an app that opts in. Android does not let you
replace the system Vulkan driver for arbitrary apps without root, so a normal
Play Store game cannot use this.

To go back, select the system driver again. Nothing on the device is replaced.

---

## What works and what does not

**If the device freezes:** hold the power button to reset it, go back to the
system driver. I saw several freezes on earlier builds and
none on this one, but I cannot rule it out on a device I have not tested.

**Games:** on this build, one Windows game was started through GameNative-Mali
in Direct3D 12 (vkd3d-proton 2.14.1) and in Direct3D 11 (DXVK 1.10.3). It
reached its menu both ways, and in Direct3D 12 its intro film played. No level
was played. That is the only game run on this build. On an earlier build, one
game running in an emulator was played for a couple of minutes.

**Direct3D 12:** set the container's DX wrapper to VKD3D. It is slow on this
chip: about 14 frames a second at 854 by 480 in the one game I started.

**DXVK 2.x:** on earlier builds it stopped at a feature (`robustBufferAccess2`)
that the driver did not report on the Mali-G610. v0.36.0 reports it. I have not
retried a Direct3D 11 game with DXVK 2.x on this build.

**Somewhat slower than stock**, as the table above shows.

**A known risk in how frames are presented.** To stop blocking the app, this
build lets the GPU wait for the previous frame. The authors of the patch series I
build from turned that mechanism off after it lost the device in rare cases in
their conformance runs on a Mali-G615. My soak did not show it, but a soak cannot
rule out something that rare. If an app stops rendering with this driver, go back to
the system driver.

---

## Getting help

I built this driver on my own GameForce Ace and test it there.

- Bug reports and questions are welcome. Open an [issue](../../issues/new) with your
  device, the driver version, the app you load it in (GameNative, Winlator, an
  emulator), the game, and what goes wrong. You can also post in
  [r/faux123](https://www.reddit.com/r/faux123/) with the **PanVK help** flair, or ask
  in the [FauxApps Discord](https://discord.gg/ceyPguKNbu).
- A [FauxVkTest](https://play.google.com/store/apps/details?id=com.faux.vktest) result
  from your device makes a report much easier to act on.
- I do not take requests for devices I do not own. If I do not have the device,
  I will not develop for it.
- I do not do remote debugging or beta testing.
- I may update this driver for myself from time to time and post it here. There
  is no schedule and no promise.

If you want to help, support the original developers listed under
[Credits](#credits).

---

## Credits

- **Mesa and the Panfrost team** wrote PanVK. This repository is a build of
  their work with patches on top. All the hard parts are theirs.
- **[zenithblue-oss](https://github.com/zenithblue-oss/panvk-kbase-android)**
  for the patch series that runs PanVK on `mali_kbase` on Android, which this
  build sits on.
- **[bylaws](https://github.com/bylaws/libadrenotools)** for AdrenoTools, which
  is the only reason a custom Vulkan driver can be loaded without root.
- **Khronos** for Vulkan-Samples, which turned out to be a far better driver
  test bench than any game.

## License

PanVK is [MIT licensed](https://gitlab.freedesktop.org/mesa/mesa/-/blob/main/docs/license.rst),
and so are the patches in this build. See [LICENSE](LICENSE).

The driver is compiled against Arm's `mali_kbase` interface headers, which are
GPL-2.0 with the Linux syscall note. That note is what allows a program to use
a kernel interface without taking on the kernel's license.

This project is not affiliated with or endorsed by Arm, Rockchip, GameForce,
Google, the Khronos Group, or the Mesa project.

---

## Sponsor

These drivers are Mesa's PanVK with my patches on top; the Mesa developers did the hard part. If my builds help you, you can sponsor my work on GitHub: https://github.com/sponsors/faux123
