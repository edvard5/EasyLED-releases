# EasyLED app downloads

Builds of the EasyLED app, which controls the EasyLED vehicle LED controller over Bluetooth. The source code lives in a private repository; this repo only holds the release files.

**Default controller PIN: `123456`.** Change it in the app under ⋮ → Device & update.

## Android

1. On the phone, open the [latest release](https://github.com/edvard5/EasyLED-releases/releases/latest).
2. Download **EasyLED.apk** and open it.
3. Allow "Install unknown apps" for your browser when asked.

When updating, if Android says the package conflicts, uninstall the old version first.

## iPhone (AltStore Classic)

Add this source in AltStore → **Sources** → **+**:

```
https://raw.githubusercontent.com/edvard5/EasyLED-releases/main/apps.json
```

Then install **EasyLED** from the source. New versions appear as updates in AltStore. AltStore refreshes the app every 7 days while AltServer is running on your computer.

You can also download **EasyLED.ipa** from the latest release and use AltStore → My Apps → **+**, or Sideloadly.

> **AltStore PAL** (the EU marketplace version) can't install this app. It only installs apps notarized by Apple. Use **AltStore Classic** (it works in the EU too) or Sideloadly.
