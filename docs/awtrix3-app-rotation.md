# AWTRIX 3 App Rotation

Pause automatic app rotation on one or more AWTRIX displays and show a built-in or custom app. Run the same script with locking disabled to resume rotation.

| Language | Blueprint file | Home Assistant |
| --- | --- | --- |
| English | [awtrix3_rotation.yaml](https://github.com/llaumgui/homeassistant_blueprint/blob/main/awtrix3_rotation.yaml) | [![Import AWTRIX 3 Rotation in Home Assistant][ico-import]][link-import] |
| Français | [awtrix3_rotation_fr.yaml](https://github.com/llaumgui/homeassistant_blueprint/blob/main/awtrix3_rotation_fr.yaml) | [![Importer Rotation AWTRIX 3 dans Home Assistant][ico-import]][link-import-fr] |

## Setup

1. Make sure your displays appear in Home Assistant as MQTT devices with an available **Device Topic** sensor. The device selector lists Blueforcer models **AWTRIX 3** and **AWTRIX Light**.
2. Go to **Settings → Automations & scenes → Blueprints → Import Blueprint** and paste the GitHub URL for your preferred language.
3. Create and save a script from the blueprint. Choose the displays and app when you run the script or call it from an automation.

## Script fields

| Field | What to configure |
| --- | --- |
| **Displays** (`screen`) | Select one or more AWTRIX devices. In YAML calls, use their Home Assistant device IDs. |
| **Lock on an app** (`lock`) | Enable to pause rotation and show the selected app. Disable to resume rotation. |
| **AWTRIX app** (`app`) | Select `Battery`, `Humidity`, `Temperature`, `Date`, or `Time`, or type a custom app name in the same field. Omit the field to lock on `Time`. The app field is used only when locking. |

If a custom app was published to `awtrix_living_room/custom/weather`, enter `weather` in the app field. Make sure the app exists on each selected display.

[ico-import]: https://my.home-assistant.io/badges/blueprint_import.svg
[link-import]: https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fllaumgui%2Fhomeassistant_blueprint%2Fblob%2Fmain%2Fawtrix3_rotation.yaml
[link-import-fr]: https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fllaumgui%2Fhomeassistant_blueprint%2Fblob%2Fmain%2Fawtrix3_rotation_fr.yaml
