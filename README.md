# Apollo NFC-1

<p align="center">
  <img src="images/nfc-1-board.jpg" alt="The Apollo NFC-1 circuit board on a wooden table, showing the NFC antenna around the PN7160 chip, the Apollo logo and NFC-1 REV-1 printed on the board" width="560">
</p>

The NFC-1 is an NFC reader, writer and emulator for Home Assistant, built on ESPHome. Tap a tag to run an automation, write your own tags from your dashboard, or let phones tap the NFC-1 to open a link.

## Key features

- **Scan tags into Home Assistant:** every tag shows up under **Settings → Tags**, ready for a **Tag** trigger, with its UID and content on the device page
- **Write tags with no phone app:** Home Assistant tags, website links and text, each read back to confirm it worked
- **Readable tag IDs:** type a name such as `Front Door` into **New Tag ID**, and **Write New HA Tag** gives the tag the ID `front-door`, so it's easy to find when you build an automation
- **Clean and format tags** to reuse them
- **Card emulation:** phones that tap the NFC-1 open the link you set, while it keeps reading tags
- **Phone detection:** phones show up as **Phone Present** and a `phone_detected` event instead of a pile of random tags
- **RGB LED and buzzer feedback** for every scan and task
- NXP PN7160 NFC controller and ESP32-C6 with 8 MB flash, Wi-Fi, Bluetooth proxy and Improv setup over Bluetooth or USB

## Supported tags

| Tags | Read | Write, clean, format |
| --- | --- | --- |
| NTAG213, NTAG215, NTAG216, MIFARE Ultralight | Yes | Yes |
| MIFARE Classic 1K | Yes | Yes |
| ISO-DEP cards (DESFire, NTAG 424, bank cards, AirTags) | UID only | No |
| Phones | Detected as a phone | No |

NTAG215 is a good choice for Home Assistant tags.

## Get started

1. Plug in the NFC-1 and connect it to Wi-Fi with Improv over Bluetooth in Home Assistant, over USB with the [Apollo installer](https://install.apolloautomation.com/#/nfc-1), or with its setup hotspot.
2. Add it to Home Assistant through the ESPHome integration.
3. Scan a tag, then find it under **Settings → Tags**.

The [getting started guide](https://wiki.apolloautomation.com/products/nfc1/setup/getting-started/) covers each step, and the [NFC-1 guides](https://wiki.apolloautomation.com/products/nfc1/examples/read-and-write-tags/) cover writing tags, card emulation, phones and automations.

## Firmware

The NFC-1 updates from Home Assistant. Pick **Stable** or **Beta** with **Firmware Channel** on its device page. The ESPHome configuration is in [`Integrations/ESPHome`](Integrations/ESPHome): `NFC-1.yaml` includes `Core.yaml`, and you can take control of it in the ESPHome Device Builder.

## Links

Discord (support, feedback and discussion): [http://dsc.gg/ApolloAutomation](http://dsc.gg/ApolloAutomation)  
Shop: [https://apolloautomation.com](https://apolloautomation.com)  
Wiki: [https://wiki.apolloautomation.com](https://wiki.apolloautomation.com/products/nfc1/introduction/)
