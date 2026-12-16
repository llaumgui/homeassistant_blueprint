# Home Assistant Blueprints

[![Author][ico-bluesky]][link-bluesky]
[![Software License][ico-license]](LICENSE)

A collection of reusable [Home Assistant](https://www.home-assistant.io/) blueprints for monitoring and automating a smart home.

## Blueprint catalog

| Blueprint | Type | Description | Minimum Home Assistant version |
| --- | --- | --- | --- |
| [Availability Check](#availability-check) | Automation | Check selected entities on a schedule and report availability issues by device. | 2026.12.0 |
| [AWTRIX 3 Notification](#awtrix-3-notification) | Script | Send an MQTT notification to one or more AWTRIX displays. Available in English and French. | 2026.12.0 |
| [AWTRIX 3 Custom App](#awtrix-3-custom-app) | Script | Create, update, or delete a custom app on one or more AWTRIX displays. Available in English and French. | 2026.12.0 |
| [AWTRIX 3 App Rotation](#awtrix-3-app-rotation) | Script | Lock one or more AWTRIX displays on a selected app or resume automatic rotation. Available in English and French. | 2026.12.0 |

## Availability Check

Availability Check looks for entities in the `unavailable` state at the times you choose. It runs your configured actions when it finds at least one unavailable entity. You can send a short device summary or include the affected entities under each device.

[![Import Availability Check in Home Assistant][ico-import]][link-import-availability-check]

![Availability Check in Home Assistant](docs/images/screenshots/availability_check.png)

### Setup

1. Use the import button above, or go to **Settings → Automations & scenes → Blueprints → Import Blueprint** and paste the [blueprint URL][link-blueprint].
2. Create an automation from **Availability Check**.
3. Configure the schedule, monitoring targets, and actions, then save the automation.

See the [Home Assistant blueprint guide][link-ha-blueprints] for import and update instructions.

### Configuration

| Input | What to configure |
| --- | --- |
| **Check schedule** | Add a **Time** trigger for each daily check. The default is **10:00**. |
| **Monitoring targets** | Combine labels, areas, floors, devices, and individual entities. Use exclusions to omit targets within a broader selection. |
| **Actions** | Choose what to run when at least one monitored entity is unavailable. For example, create a persistent Home Assistant notification or send a mobile notification. |

An affected device appears once if any of its monitored entities is unavailable. To monitor only the temperature reading of a pool sensor, select the temperature entity directly. Selecting the whole device also checks its other entities, such as battery and calibration.

### Notification variables

| Variable | Contents |
| --- | --- |
| `entities` | List of unavailable entity names, including entities without a registered device. |
| `devices` | List of affected devices. Each entry has an `id`, a `name`, and an `entities` list containing the unavailable monitored entities for that device. |

For a compact notification, use `{{ devices | map(attribute='name') | join('\n') }}`. To list every unavailable entity on its own line, use `{{ entities | join('\n') }}`.

### Example notification

In **Actions**, add **Persistent notification: Create** and paste this template into its **Message** field.

```jinja
📦 Affected devices: {{ devices | count }}
🔹 Unavailable entities: {{ entities | count }}

{% for device in devices %}
- {{ device.name }}
{%- for entity_name in device.entities %}
  - {{ entity_name }}
{%- endfor %}
{%- endfor %}
```

The example shows the overall entity count and the breakdown for registered devices. To include standalone entities in the message body, use the flat `entities` list.

## AWTRIX 3 Notification

Send the same notification to one or more AWTRIX displays from a script or an automation. The blueprint reads each display’s MQTT prefix from its **Device Topic** sensor and publishes to `<prefix>/notify`.

| Language | Blueprint file | Home Assistant |
| --- | --- | --- |
| English | [awtrix3_notify.yaml](awtrix3_notify.yaml) | [![Import AWTRIX 3 Notification in Home Assistant][ico-import]][link-import-awtrix3-notify] |
| Français | [awtrix3_notify_fr.yaml](awtrix3_notify_fr.yaml) | [![Importer Notification AWTRIX 3 dans Home Assistant][ico-import]][link-import-awtrix3-notify-fr] |

### Setup

1. Make sure your displays appear in Home Assistant as MQTT devices with an available **Device Topic** sensor. The device selector lists Blueforcer models **AWTRIX 3** and **AWTRIX Light**.
2. Import your preferred language using the button above, or paste the blueprint file’s GitHub URL into **Settings → Automations & scenes → Blueprints → Import Blueprint**.
3. Create and save a script from the blueprint. You choose the displays when you run the script or add it as an action in an automation.

### Script fields

| Field | What to configure |
| --- | --- |
| **Displays** (`screen`) | Select one or more AWTRIX devices. In YAML calls, use their Home Assistant device IDs. |
| **Message** (`message`) | Enter the text to display. |
| **Icon** (`icon`, `push_icon`) | Optionally choose an icon ID or filename and how the icon moves as the text scrolls. |
| **Appearance** (`color`, `rainbow`) | Set a hexadecimal text color or enable the rainbow effect. |
| **Timing** (`repeat`, `duration`) | Set the number of times the text scrolls and the display duration in seconds. |
| **Notification behavior** (`stack`, `hold`) | Queue the notification or replace the one currently on screen. Enable hold to keep the notification visible until dismissed. |

If a display’s **Device Topic** sensor is missing or unavailable, the script logs a warning and continues with the other selected displays.

## AWTRIX 3 Custom App

Create or update a custom app on one or more AWTRIX displays, or delete it by publishing an empty payload. The blueprint reads each display’s MQTT prefix from its **Device Topic** sensor and publishes to `<prefix>/custom/<app_name>`.

| Language | Blueprint file | Home Assistant |
| --- | --- | --- |
| English | [awtrix3_custom_app.yaml](awtrix3_custom_app.yaml) | [![Import AWTRIX 3 Custom App in Home Assistant][ico-import]][link-import-awtrix3-custom-app] |
| Français | [awtrix3_custom_app_fr.yaml](awtrix3_custom_app_fr.yaml) | [![Importer Application personnalisée AWTRIX 3 dans Home Assistant][ico-import]][link-import-awtrix3-custom-app-fr] |

### Setup

1. Make sure your displays appear in Home Assistant as MQTT devices with an available **Device Topic** sensor. The device selector lists Blueforcer models **AWTRIX 3** and **AWTRIX Light**.
2. Import your preferred language using the button above, or paste the blueprint file’s GitHub URL into **Settings → Automations & scenes → Blueprints → Import Blueprint**.
3. Create and save a script from the blueprint. Select the displays and app name when you run the script or call it from an automation.

### Script fields

| Field | What to configure |
| --- | --- |
| **Displays** (`screen`) | Select one or more AWTRIX devices. In YAML calls, use their Home Assistant device IDs. |
| **App name** (`application`) | Enter the custom app name without spaces or `/`, `+`, or `#`, for example `living_room_weather`. |
| **Message** (`message`) | Set the text shown in the app. Defaults to `Message`. |
| **Icon** (`icon`, `push_icon`) | Optionally set an icon ID or filename and how it moves with the scrolling text. |
| **Appearance** (`color`, `rainbow`) | Set the hexadecimal text color or enable the rainbow gradient. |
| **Timing and display** (`repeat`, `duration`) | Set the scroll count and how long the app stays on screen during rotation. |
| **Progress** (`progress`) | Set the progress bar value from 0 to 100%. |
| **Delete** (`delete`) | Enable to delete the named custom app. Other app content fields are ignored. |

When **Delete** is disabled, running the script creates the app if it does not exist and updates it if it does. Each display is handled independently; if its **Device Topic** sensor is missing, unavailable, or ambiguous, the script logs a warning and continues with the other selected displays.

## AWTRIX 3 App Rotation

Pause automatic app rotation on one or more AWTRIX displays and show a built-in or custom app. Run the same script with locking disabled to resume rotation.

| Language | Blueprint file | Home Assistant |
| --- | --- | --- |
| English | [awtrix3_rotation.yaml](awtrix3_rotation.yaml) | [![Import AWTRIX 3 Rotation in Home Assistant][ico-import]][link-import-awtrix3-rotation] |
| Français | [awtrix3_rotation_fr.yaml](awtrix3_rotation_fr.yaml) | [![Importer Rotation AWTRIX 3 dans Home Assistant][ico-import]][link-import-awtrix3-rotation-fr] |


### Setup

1. Make sure your displays appear in Home Assistant as MQTT devices with an available **Device Topic** sensor. The device selector lists Blueforcer models **AWTRIX 3** and **AWTRIX Light**.
2. Go to **Settings → Automations & scenes → Blueprints → Import Blueprint** and paste the GitHub URL for your preferred language.
3. Create and save a script from the blueprint. Choose the displays and app when you run the script or call it from an automation.

### Script fields

| Field | What to configure |
| --- | --- |
| **Displays** (`screen`) | Select one or more AWTRIX devices. In YAML calls, use their Home Assistant device IDs. |
| **Lock on an app** (`lock`) | Enable to pause rotation and show the selected app. Disable to resume rotation. |
| **AWTRIX app** (`app`) | Select `Battery`, `Humidity`, `Temperature`, `Date`, or `Time`, or type a custom app name in the same field. Omit the field to lock on `Time`. The app field is used only when locking. |

If a custom app was published to `awtrix_living_room/custom/weather`, enter `weather` in the app field. Make sure the app exists on each selected display.

[ico-bluesky]: https://img.shields.io/static/v1?label=Author&message=llaumgui&color=208bfe&logo=bluesky&style=flat-square
[link-bluesky]: https://bsky.app/profile/llaumgui.kulakowski.fr
[ico-license]: https://img.shields.io/github/license/llaumgui/homeassistant_blueprint?style=flat-square
[ico-import]: https://my.home-assistant.io/badges/blueprint_import.svg
[link-import-availability-check]: https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fllaumgui%2Fhomeassistant_blueprint%2Fblob%2Fmain%2Favailability_check.yaml
[link-import-awtrix3-rotation]: https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fllaumgui%2Fhomeassistant_blueprint%2Fblob%2Fmain%2Fawtrix3_rotation.yaml
[link-import-awtrix3-rotation-fr]: https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fllaumgui%2Fhomeassistant_blueprint%2Fblob%2Fmain%2Fawtrix3_rotation_fr.yaml
[link-import-awtrix3-custom-app]: https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fllaumgui%2Fhomeassistant_blueprint%2Fblob%2Fmain%2Fawtrix3_custom_app.yaml
[link-import-awtrix3-custom-app-fr]: https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fllaumgui%2Fhomeassistant_blueprint%2Fblob%2Fmain%2Fawtrix3_custom_app_fr.yaml
[link-blueprint]: https://github.com/llaumgui/homeassistant_blueprint/blob/main/availability_check.yaml
[link-ha-blueprints]: https://www.home-assistant.io/docs/automation/using_blueprints/
