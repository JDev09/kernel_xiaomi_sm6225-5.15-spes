# kernel_xiaomi_sm6225-5.15-spes (WIP)

Fork base: `chickendrop89/device_xiaomi_gemstones-kernel` (msm-5.15, SM6225 family: topaz/tapas/sapphire).

## Goal
Port/build Xiaomi Redmi Note 11 (spes/spesn, SM6225/SD680, khaje/bengal) on Linux 5.15.

## What's added in this fork
- `arch/arm64/configs/vendor/spes_GKI.config` - WIP device config fragment (from 4.19 spes-perf_defconfig).
- `reference/spes-4.19/` - reference DTS/defconfig from the known 4.19 spes tree.
- `arch/arm64/boot/dts/vendor/qcom/spes/` (WIP) - 5.15 DTS port drafts based on khaje-idp base.
- `.github/workflows/build-spes.yml` - CI build workflow.

## Status
WIP port. Baseline 5.15 SM6225 build is being validated in CI. Spes DTS is a draft adaptation from 4.19 and **not boot-validated**.

## Important
- SD680 (spes) and SD685 (topaz/tapas) share SM6225 platform.
- This is a device port, not a version bump.
- Boot/peripherals are NOT guaranteed without matching vendor/ROM and hardware testing.
