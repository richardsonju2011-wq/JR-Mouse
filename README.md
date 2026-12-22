# JR Mouse

An iPhone Bluetooth HID mouse and trackpad for your own computers. No Windows companion app or Wi-Fi required.

## Build 001

The first candidate builds [darwin-bt-remote](https://github.com/jqssun/darwin-bt-remote) (AGPL-3.0) from upstream main with a JR Mouse display name and a separate bundle identifier. The upstream Bluetooth stack and UI remain intact; a custom JR interface is not implemented yet. Each build records the exact upstream commit. Future builds should pin a qualified upstream revision.

Open the Actions tab and run Build JR Mouse IPA if no run starts automatically. Successful builds upload an unsigned iOS device IPA, corresponding modified upstream source, license, and SHA-256 checksum. The IPA requires signing before installation. No Apple credentials are requested by CI.

## Hardware qualification

After installation, pair with your own Windows PC in Bluetooth settings. Verify cursor movement, left/right click, scroll, drag, disconnection and reconnection. A successful compile is not proof of hardware compatibility.

Upstream author and contributors retain their copyright. See the upstream AGPL-3.0 license; the build workflow in this repository is offered under AGPL-3.0-or-later.
