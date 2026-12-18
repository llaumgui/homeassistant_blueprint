# AWTRIX 3 Custom App

Create or update a custom app on one or more AWTRIX displays, or delete it by publishing an empty payload. The blueprint reads each display’s MQTT prefix from its **Device Topic** sensor and publishes to `<prefix>/custom/<app_name>`.

| Language | Blueprint file | Home Assistant |
| --- | --- | --- |
| English | [awtrix3_custom_app.yaml](https://github.com/llaumgui/homeassistant_blueprint/blob/main/awtrix3_custom_app.yaml) | [![Import AWTRIX 3 Custom App in Home Assistant][ico-import]][link-import] |
| Français | [awtrix3_custom_app_fr.yaml](https://github.com/llaumgui/homeassistant_blueprint/blob/main/awtrix3_custom_app_fr.yaml) | [![Importer Application personnalisée AWTRIX 3 dans Home Assistant][ico-import]][link-import-fr] |

## Setup

1. Make sure your displays appear in Home Assistant as MQTT devices with an available **Device Topic** sensor. The device selector lists Blueforcer models **AWTRIX 3** and **AWTRIX Light**.
2. Import your preferred language using the button above, or paste the blueprint file’s GitHub URL into **Settings → Automations & scenes → Blueprints → Import Blueprint**.
3. Create and save a script from the blueprint. Select the displays and app name when you run the script or call it from an automation.

## Script fields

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

## Example

These examples show how to turn Home Assistant state changes into useful AWTRIX custom apps.

### Track my electric vehicle's charging status

This example shows the Dacia's battery level on AWTRIX displays while it is at home and charging. The custom app is removed when the car is not charging.

![Track my electric vehicle's charging status](images/dacia.png)

```yaml
alias: Awtrix Dacia
description: Custom app for monitoring the Dacia's charging status.
triggers:
  - trigger: state
    entity_id:
      - sensor.dacia_batterie
    id: batterie
  - trigger: state
    entity_id:
      - sensor.dacia_etat_de_charge
    id: charge
conditions:
  - condition: template
    value_template: '{{trigger.to_state.state != ''unavailable''}}'
  - condition: state
    entity_id: device_tracker.dacia_emplacement
    state: home
actions:
  - if:
      - condition: trigger
        id:
          - batterie
      - condition: state
        entity_id: sensor.dacia_etat_du_branchement
        state: plugged
      - condition: state
        entity_id: sensor.dacia_etat_de_charge
        state: charge_in_progress
    then:
      - action: script.application_personnalisee_awtrix_3
        metadata: {}
        data:
          message: Dacia
          progress: '{{ trigger.to_state.state }}'
          application: Dacia
          icon: '7281'
          screen: []
    else:
      - action: script.application_personnalisee_awtrix_3
        metadata: {}
        data:
          application: Dacia
          delete: true
          screen: []
mode: queued
max: 5
```

### Track my 3D printing status

This example shows the 3D printer's progress on AWTRIX displays while a print is running. The custom app is removed when the printer is not printing.

![Track my 3D printing status](images/printing.png)

```yaml
alias: Awtrix Impression 3D
description: Custom app for tracking 3D printer progress.
triggers:
  - trigger: state
    entity_id:
      - sensor.sidewinder_x4_pro_progress
    id: progress
  - trigger: state
    entity_id:
      - sensor.sidewinder_x4_pro_current_print_state
    id: state
conditions:
  - condition: template
    value_template: '{{trigger.to_state.state != ''unavailable''}}'
actions:
  - if:
      - condition: trigger
        id:
          - progress
      - condition: state
        entity_id: sensor.sidewinder_x4_pro_current_print_state
        state: printing
    then:
      - action: script.application_personnalisee_awtrix_3
        metadata: {}
        data:
          message: Print
          progress: '{{ trigger.to_state.state }}'
          application: Printer3D
          icon: '51841'
          screen: []
    else:
      - action: script.application_personnalisee_awtrix_3
        metadata: {}
        data:
          delete: true
          application: Printer3D
          screen: []
mode: queued
max: 5
```

[ico-import]: https://my.home-assistant.io/badges/blueprint_import.svg
[link-import]: https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fllaumgui%2Fhomeassistant_blueprint%2Fblob%2Fmain%2Fawtrix3_custom_app.yaml
[link-import-fr]: https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fllaumgui%2Fhomeassistant_blueprint%2Fblob%2Fmain%2Fawtrix3_custom_app_fr.yaml
