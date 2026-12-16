# AWTRIX 3 Notification

Send the same notification to one or more AWTRIX displays from a script or an automation. The blueprint reads each display’s MQTT prefix from its **Device Topic** sensor and publishes to `<prefix>/notify`.

| Language | Blueprint file | Home Assistant |
| --- | --- | --- |
| English | [awtrix3_notify.yaml](https://github.com/llaumgui/homeassistant_blueprint/blob/main/awtrix3_notify.yaml) | [![Import AWTRIX 3 Notification in Home Assistant][ico-import]][link-import] |
| Français | [awtrix3_notify_fr.yaml](https://github.com/llaumgui/homeassistant_blueprint/blob/main/awtrix3_notify_fr.yaml) | [![Importer Notification AWTRIX 3 dans Home Assistant][ico-import]][link-import-fr] |

## Setup

1. Make sure your displays appear in Home Assistant as MQTT devices with an available **Device Topic** sensor. The device selector lists Blueforcer models **AWTRIX 3** and **AWTRIX Light**.
2. Import your preferred language using the button above, or paste the blueprint file’s GitHub URL into **Settings → Automations & scenes → Blueprints → Import Blueprint**.
3. Create and save a script from the blueprint. You choose the displays when you run the script or add it as an action in an automation.

## Script fields

| Field | What to configure |
| --- | --- |
| **Displays** (`screen`) | Select one or more AWTRIX devices. In YAML calls, use their Home Assistant device IDs. |
| **Message** (`message`) | Enter the text to display. |
| **Icon** (`icon`, `push_icon`) | Optionally choose an icon ID or filename and how the icon moves as the text scrolls. |
| **Appearance** (`color`, `rainbow`) | Set a hexadecimal text color or enable the rainbow effect. |
| **Timing** (`repeat`, `duration`) | Set the number of times the text scrolls and the display duration in seconds. |
| **Notification behavior** (`stack`, `hold`) | Queue the notification or replace the one currently on screen. Enable hold to keep the notification visible until dismissed. |

If a display’s **Device Topic** sensor is missing or unavailable, the script logs a warning and continues with the other selected displays.

[ico-import]: https://my.home-assistant.io/badges/blueprint_import.svg
[link-import]: https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fllaumgui%2Fhomeassistant_blueprint%2Fblob%2Fmain%2Fawtrix3_notify.yaml
[link-import-fr]: https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fllaumgui%2Fhomeassistant_blueprint%2Fblob%2Fmain%2Fawtrix3_notify_fr.yaml
