# chagalllte-releases

Builds for the Samsung Galaxy Tab S 10.5 LTE (SM-T805 / chagalllte).

## Installation

Use TWRP 3.7.0_9-0 for chagalllte (https://dl.twrp.me/chagalllte/).

Clean install (from another ROM, or when switching between vanilla and
GApps):

1. Copy the zip to your microSD card and boot into TWRP.
2. Wipe > Advanced Wipe: Dalvik / ART Cache, System, Data and Cache.
3. Install the zip.
4. Reboot to System.

To update within the same variant, flash the newer zip in TWRP without
wiping, or use Settings > System > System updates > Install local
update.

## Support

XDA: [eightscrow](https://xdaforums.com/m/eightscrow.12966257/)

## Sources

- Kernel: https://github.com/eightscrow/android_kernel_samsung_exynos5420
- chagalllte: https://github.com/eightscrow/android_device_samsung_chagalllte
- chagall-common: https://github.com/eightscrow/android_device_samsung_chagall-common
- universal5420-common: https://github.com/eightscrow/android_device_samsung_universal5420-common
- hardware/samsung: https://github.com/eightscrow/android_hardware_samsung
