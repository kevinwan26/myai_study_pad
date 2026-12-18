# My AI Study Pad

[中文](README.md) · [Downloads and checksums](https://github.com/kevinwan26/myai_study_pad/releases/tag/v1.0.0) · [Light Manager source](https://github.com/kevinwan26/thinksmart-light-manager)

We turned a retired Lenovo ThinkSmart Hub 11H0 into a shared living-room touchscreen. Children can review mistakes, recite poetry and play math games. The family can check the weather, browse photos or leave a large clock on display.

![Study home screen](Document/01/study.jpg)

## Build along

The episode notes, transcripts and diagrams are in Chinese.

1. [A tour of the two home screens](Document/01/) — see how the family switches between learning, photos and the clock.
2. [Dual boot on a 128 GB drive](Document/02/) — inspect the hardware, back up Windows, make a USB installer and install Ubuntu alongside Windows.
3. [Control the two lights](Document/03/) — compare USB events with camera footage, test each light and map playback levels to the ring. See the [command guide](Document/03/guide.md).
4. Next up — building the launcher, including profiles, app shortcuts and settings.

Our unit has four cores, eight threads, 8 GB RAM and a 128 GB SSD. Ubuntu 24.04 LTS manages the display, audio and USB devices. Waydroid runs compatible Android apps in a container. We kept Windows for comparison. Child account restrictions and automatic return to the clock need separate host configuration.

## Choose a download

[Release v1.0.0](https://github.com/kevinwan26/myai_study_pad/releases/tag/v1.0.0) bundles two apps. Match your architecture and check the file against SHA256SUMS.txt before installation.

**Big Face Clock 2.0.2** offers large digits, flip and analog faces, calendar layouts, portrait and landscape orientation, adjustable fonts and themes. On Android 7 or later, choose the ARM64 APK for compatible phones and tablets or the x86_64 APK for a matching Android environment. Both use package ID `com.kk.bigfaceclock`. For a running x86_64 Waydroid session, run:

```sh
waydroid app install ./BigFaceClock-2.0.2-build53-x86_64.apk
waydroid app launch com.kk.bigfaceclock
```

**ThinkSmart Light Manager 0.2.0** is a user-space utility for the 11H0. The Ubuntu x86_64 tarball supports independent switches and audio response. Allow about 40 seconds for the top light to turn off. Microphone input is opt-in. Our once-per-boot action is configured separately. The Windows x64 ZIP includes an unsigned launcher. Hardware diagnostics showed idle, incoming call and steady light presets. The new GUI awaits hardware confirmation. Independent switches and audio response are pending on Windows. Always verify the physical lights visually.

![Four observed light configurations](Document/03/lights.jpg)

## Roadmap

We plan to open-source the software in stages. Light Manager source is available in its own repository. This collection currently includes the guides and clock APKs. The launcher and clock source are next, followed by the photo frame, logic games, mistake review, poetry, subject practice, conversation assistant and home dashboard.

[Report a problem](https://github.com/kevinwan26/myai_study_pad/issues) with your model, OS, version and steps. Remove identifiers and family data from screenshots.
