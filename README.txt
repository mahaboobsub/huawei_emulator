Huawei HMS Push Emulator - Portable Package
===========================================

How to run on any Windows PC (No Android Studio needed):
1. Unzip this entire folder (e.g. to C:\Huawei_HMS_Push_Emulator_Portable).
2. Double-click: start_huawei_emulator.bat
   - It automatically sets ANDROID_SDK_ROOT, ANDROID_AVD_HOME, and updates Pixel_7_HMS.ini.
   - Wait 30-60 seconds for Android 14 (Pixel_7_HMS with HMS Core + Nova Push Demo) to boot.
3. Optional: If you ever need to reinstall the demo app:
   sdk\platform-tools\adb.exe install -r app-debug.apk

Note: Hardware virtualization (Intel VT-x / AMD-V) must be enabled in Windows/BIOS.
