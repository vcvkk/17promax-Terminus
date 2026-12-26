# Terminus for iPhone 17 Pro Max

This is a fork of [Revealer-team/Terminus](https://github.com/Revealer-team/Terminus).
It adds support for **iPhone 17 Pro Max (`iPhone18,2`) on iOS 27 beta 4 (build `24A5390f`)**, including a Demo PoC.

This fork covers one exact device and build. Other targets belong to the
upstream project and are unchanged. See [Credits and License](#credits-and-license).

## What was added for the iPhone 17 Pro Max port

- **Exact target profile** (`sources/krw/target_profile.m`): the
  `iphone18,2-24A5390f-kaslr` row with addresses from the exact 24A5390f
  kernelcache (byte-identical between iPhone18,1 and iPhone18,2) and its
  AppleH16ANEInterface, including the hostVMInfo64 and bulk/ack cache slots.
- **ANE carrier retargeting** (`sources/krw/krw.m`): a
  `retargetableH18Seed` path permits the shipped `zero_h18_template.hwx`
  (source HWX subtype 11) to be retargeted in memory to subtype 10 for this
  profile. Read, write-max and exact-write carriers are retargeted from their
  source subtype 7 to subtype 10.
- **17 Pro Max / H18 ANE geometry**: read sink planes 237/238, context
  planes 251/252, write planes 93/94, zero/redirect planes 105/106 and
  103/104, zero map count 2. The 24A5390f build uses
  `readPostObjectLinkOffset` 0x2700 and `exactBindVectorOffset` 0x150
  (`0x10` below the earlier 24A446 H18 build's 0x2710/0x160). The read
  aux/envelope pair and exact descriptor vector follow the profile's
  post-object link at +0x38/+0x40 (`0x2738`/`0x2740`), so they move with it.
  The profile's writable scratch window is the final 0x3000 bytes of the live
  IOMobileGraphics trace ring (`0xfffffe000b968f60`-`0xfffffe000b96bf60`).
- **Demo PoC** (`demo/`): the iPhone17 Pro Max target entry and RemoteCall
  offsets, plus a UIKit interface named **17pro-poc** with a large
  **EXPLOIT** button and a live, scrollable log view above it.
  `Documents/Demo.log` records UI phases, KRW initialization, Duo
  connect/attach, error details and the RemoteCall result. `--auto-run` is
  retained.
- **Build compatibility**: the SwiftUI Demo was replaced with
  `demo/app/demo_ui.m` because the Swift 6.0 compiler in Xcode 16.2 cannot
  import the iOS 27 Swift interfaces. App icons are bundled as explicit PNGs
  through `CFBundleIcons` (the 1024 source remains in
  `demo/app/Assets.xcassets/AppIcon.appiconset/`).
- **Validation records**: the 24A5390f port is derived off-device and has no
  runtime record yet. The preceding iPhone17 Pro / 24A446 logs in
  [docs/validation/iphone18,1-24a446/README.md](docs/validation/iphone18,1-24a446/README.md)
  remain as reference validation of the shared H18 flow.

## Build and run

The exact-build kernelcache is **not committed**. For offline KASLR recovery,
place the iPhone17 Pro Max 24A5390f kernelcache in the Demo app bundle as:

```text
kernelcache.iphone18,2-24A5390f-kaslr
```

The 24A5390f file is byte-identical across iPhone18,1 and iPhone18,2, so either
model's extracted `kernelcache.release.*` works for that name.

Build the Demo without signing first:

```sh
xcodebuild -project demo/Demo.xcodeproj \
  -target Demo -configuration Release -sdk iphoneos27.0 \
  CODE_SIGNING_ALLOWED=NO build
```

Use your own Apple signing identity and provisioning profile, and set
`PRODUCT_BUNDLE_IDENTIFIER` to an App ID allowed by that profile. No signed
IPA or provisioning profile is included in this repository. The detailed
build, signing and troubleshooting notes are in
[docs/IPHONE18_2_24A5390f.md](docs/IPHONE18_2_24A5390f.md).

On the device, open **17pro-poc**, press **EXPLOIT**, and leave the app
running until it reports `done!`. The RemoteCall overlay remains on the
SpringBoard after the app exits. Cleanup is boot-scoped: **reboot the device
before another test**.

## Validation

The current iPhone17 Pro Max / 24A5390f profile is derived off-device from the
exact kernelcache and AppleH16ANEInterface; its ANE geometry and RemoteCall
offsets match the earlier 24A446 H18 layout with the build-specific offsets
shifted by -0x10. It has not been runtime-validated yet.

The preceding iPhone17 Pro / 24A446 port passed the same H18 demo flow on
stock hardware:

- KASLR recovery and `KRW_API INIT ready`
- Kernel read (`KREAD PASS 0xfffffe0053ab0400 -> 0x14000a24d503409f`)
- Unaligned, cross-qword kernel write with neighbor preservation and exact
  restore (`KWRITE PASS`, `CLEAN_WRITE PASS`)
- Acknowledged bulk read/write/restore (`KBULK PROBE PASS`)
- SpringBoard RemoteCall (`RC DUO PASS`, `RC DUO CALL overlay=PASS`,
  `RemoteCall overall=PASS`)

Those selected success logs are in
[docs/validation/iphone18,1-24a446/](docs/validation/iphone18,1-24a446/).
This is a research demonstration, not a complete jailbreak, root, persistence,
AMFI bypass or SPTM bypass.

## Credits and License

This fork exists because of the **[Revealer-team/Terminus](https://github.com/Revealer-team/Terminus)**
project. All original Terminus code, the ANE exploit, HWX carrier work, kernel
read/write API and RemoteCall research belong to its authors and contributors.
The full original instructions live at the upstream repository.

- [0xjohnny](https://x.com/0xjohnny) for developing the ANE kernel exploit.
- [@ecc521](https://x.com/ecc521) for the freed-page KASLR slide resolver.
- [forcequit](https://x.com/forcequitOS) for the RemoteCall work.
- [htrowii](https://x.com/htrowii) for ANE research that helped exploit the bug.
- [weezerOSINT](https://x.com/weezerOSINT) for facilitating the team effort
  and creating [Zword](https://github.com/sai2fast/zword), used for high-speed
  reverse engineering.

### Additional credits

- [libgrabkernel2](https://github.com/alfiecg24/libgrabkernel2) by
  [Alfie CG](https://github.com/alfiecg24) for exact-build kernelcache
  downloading.
- [XPF](https://github.com/opa334/XPF) by opa334.
- [darksword-kexploit-fun](https://github.com/wh1te4ever/darksword-kexploit-fun)
  by wh1te4ever.
- [Dopamine](https://github.com/opa334/Dopamine) by opa334.
- [libkrw](https://github.com/Siguza/libkrw) by Siguza.

Terminus is licensed under the GNU General Public License 3.0, with exceptions
to [Dopamine](https://github.com/opa334/Dopamine) and any **open-source, MIT
licensed** forks derived from Dopamine. See [LICENSE.txt](LICENSE.txt).
