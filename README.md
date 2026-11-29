Copyright (C) 2026 The LineageOS Project

Device tree for OnePlus Nord CE4 Lite 5G
=========================================
# How to use?
**Clone the repo to device/oneplus/camry**
```
git clone https://github.com/diathequeen/android_device_oneplus_camry.git -b lineage-24.0_exp device/oneplus/camry
git clone https://github.com/diathequeen/android_device_oneplus_sm6375-common -b lineage-24.0_exp device/oneplus/sm6375-common
```

**Don't forget cloning Custom HALs**
```
git clone https://github.com/diathequeen/android_hardware_qcom-caf_common.git hardware/qcom-caf/common
git clone https://github.com/diathequeen/android_hardware_qcom-caf_sm6375-blair.git hardware/qcom-caf/sm6375-blair
ln -sf ../common/os_pickup_qssi.bp hardware/qcom-caf/sm6375-blair/Android.bp
```

***In case you wanna switch branches (not recommended imo)***
```
git switch lineage-24.0 
```
You can use `git branch --list` to see available branches.

**To start a build (from the root of lineage source)**
```
source build/envsetup.sh
lineage_camry-cp2a-user # or userdebug or eng
mka bacon
```
