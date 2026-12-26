# Device profiles

Exact machine/build records used while deriving Terminus target profiles.
They are evidence for bring-up, not runtime-loaded configuration; the active
table lives in [target_profile.m](../sources/krw/target_profile.m).

Kernel addresses, ANE geometry and build metadata are never transferred
between profile rows.

## Previous reference port

- `iPhone18,1` / `24A446` (iPhone 17 Pro, iOS 27.0.1): runtime-validated
  reference for the shared H18 flow; its active profile row was replaced by
  `iPhone18,2` / `24A5390f` in this port. The evidence JSON and validation
  logs are kept for reference.

## Current candidate port

- `iPhone18,2` / `24A5390f` (iPhone 17 Pro Max, iOS 27 beta 4): addresses and
  RemoteCall offsets are derived off-device from the exact 24A5390f
  kernelcache (byte-identical to the iPhone18,1 fileset) and its
  AppleH16ANEInterface. The ANE stack geometry matches the 24A446 H18 layout
  with the build-specific data offsets shifted by -0x10. Not yet runtime
  validated.
