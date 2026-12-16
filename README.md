# Home Assistant Blueprints

[![Author][ico-bluesky]][link-bluesky]
[![Software License][ico-license]](LICENSE)

A collection of reusable [Home Assistant](https://www.home-assistant.io/) blueprints for monitoring and automating a smart home.

## Blueprint catalog

| Blueprint | Description | Minimum Home Assistant version |
| --- | --- | --- |
| [Availability Check](#availability-check) | Check selected entities on a schedule and report availability issues by device. | 2026.12.0 |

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

[ico-bluesky]: https://img.shields.io/static/v1?label=Author&message=llaumgui&color=208bfe&logo=bluesky&style=flat-square
[link-bluesky]: https://bsky.app/profile/llaumgui.kulakowski.fr
[ico-license]: https://img.shields.io/github/license/llaumgui/seedboxsync?style=flat-square
[ico-import]: https://my.home-assistant.io/badges/blueprint_import.svg
[link-import-availability-check]: https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fllaumgui%2Fhomeassistant_blueprint%2Fblob%2Fmain%2Favailability_check.yaml
[link-blueprint]: https://github.com/llaumgui/homeassistant_blueprint/blob/main/availability_check.yaml
[link-ha-blueprints]: https://www.home-assistant.io/docs/automation/using_blueprints/
