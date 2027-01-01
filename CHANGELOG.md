# Changelog

## Repository automation

- Publish the current `0.1` APK from the explicit `v0.1` tag.
- Keep `main` builds as Actions artifacts and require an explicit tag for future Releases.
- Support an optional stable GitHub Actions signing secret; otherwise use a per-build development key.


## Hardware verification

- Verified that the module installs and runs on a Xiaomi 17 Pro Max with HyperOS `OS4.0.6.0.XPBCNXM` and `OS4.0.10.0.XPBCNXM` (Android 17).

## 0.2.1

- Fixed `IllegalArgumentException: Receiver not registered` crash in `com.miui.powerkeeper` when starting after `sys.boot_completed=1` (avoid registering `ACTION_BOOT_COMPLETED` when boot is already complete, use `Application` context, and guard `unregisterReceiver`).

## 0.2

- Removed hardcoded `SDK_INT` and `Build.VERSION.INCREMENTAL` firmware version gates; hooks now activate via runtime method-signature, return-type, and deoptimization verification with atomic rollback and `BootGuard` circuit-breaker protection.

## 0.1

- Added a boot-only circuit breaker for the `system_server` and PowerKeeper hook groups.
- Skip business hooks after an incomplete startup instead of retrying automatically.
- Added the checked `ActionExecute.dealRetryUid` protection for the target UID.
- Added English handoff and architecture documentation.

## 0.1.0

- Added the first firmware-scoped PowerKeeper and Greeze protection hooks.
- Added the one-time policy editor and restore action.
- Added a Windows build script and a pinned GitHub Actions workflow.