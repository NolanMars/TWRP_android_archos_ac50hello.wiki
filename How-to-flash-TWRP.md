1.Unlock developer options

2.Allow OEM unlock (and activate ADB debug)

3.Reboot to bootloader (`adb reboot fastboot`)

4.Unlock your bootloader (`fastboot oem unlock`)(Do not lock back your bootloader after device tweaking or you will brick)

5.In fastboot flash this TWRP image (`fastboot flash recovery twrp-3.5.2_9-0-ac50hello-userdebug.img`)

6.Reboot in recovery (`fastboot reboot recovery` WHILE pushing the + button and then follow on screen instructions)

7. And voilà you have now TWRP installed

Know I advise you to backup your device (avoid flashing back, and never flash someone else, IMEI/NVRAM or other critical partition like that).
Feel free from now on to flash : Magisk for root, OpenGapps for clean Google apps, GSI rom for latest Android, or anything you like.
AC50HELLO is "ARM 32-bit, A-only" for Treble/GSI rom.
