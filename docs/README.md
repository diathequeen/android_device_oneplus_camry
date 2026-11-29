# **To develop, to extract blobs, etc..**
```
./extract-files.py /path/to/ota/dump
```
*A vendor tree should generate.*

## When using extract-files.py
Note that it generates `vendor/oneplus/sm6375-common` too - don't forget to use these two together to patch, commit and fix.

### ***You may be wanting a breakdown for anything***
All `vendor/oneplus/camry` errors (e.g. `undefined dependency`, `partitions are different (odm) != (vendor)`) means *you need to apply fixes to changes you made inside* `device/oneplus/camry`, especially `proprietary-files.txt` or `proprietary-firmware.txt` that `extract-files.py` *parses* to *generate vendor tree*. Every error that doesn't mention vendor must be having problems with BoardConfig.mk or device.mk. For example you passed the first step checking Android.bp files and Kati gets failed with something like:
```
Offending Entries:
libAncHumanRetain
libXOXO
libOXOX
libIDK etc..
```
That simply means you set a wrong module in `PRODUCT_PACKAGES` inside device.mk or common.mk (common.mk inside sm6375-common tree) or you added a right module but forgot to define `PRODUCT_SOONG_NAMESPACES`, a path where this module is defined (Typically Android.bp having 
```
soong_namespace {
}
```
in it) 
Don't get fooled by pathing like device/oneplus/camry/lineage_camry.mk though.
The root of the problem may be laying anywhere and `PRODUCT_PACKAGES` isn't defined inside lineage_camry.mk. You can also have a problem with generated vendor tree. camry-vendor.mk defines extracted blobs inside `PRODUCT_PACKAGES` too, so you're warned.
