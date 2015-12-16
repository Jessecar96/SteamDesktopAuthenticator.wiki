##Prequisites:
- [ADB](http://developer.android.com/intl/es/tools/help/adb.html)
- An Android phone (doesn't need to be rooted)
- A connection to the device

##How-to:

1. On the main form, click on "Setup New Account".
2. Click on "Import from Android device".
3. From there it will wait for a device to be detected. You can also click on "Connect to ADB over WiFi" to connect to your device over WiFi.
- If it's the first time you connect to your device via ADB, follow the instructions on the top of the window.
4. When a device is detected, it will start checking and extracting.
5. If more than one account is detected on the phone, a dialog will popup asking you to choose one.
6. When it's done, login to your account.

You can safely remove phone-extracted accounts directly from the manifest, but **make sure it was extracted from your phone, or you will lose access to your account.**
You can also have both your phone and SDA linked to your SG account at the same time.