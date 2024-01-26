Note: This is not currently available for the `sofar-me-3000.json` configuration, if you want to copy it across from the sofar-hyd-ep.json please be my guest! :) 

1. Make sure you have the [MQTT plugin](https://www.home-assistant.io/integrations/mqtt/) installed

1. Copy the configuration files from the ha folder (or symlink) them to you Home Assistant config folder.

    ```bash
    cp ha/{automations, mqtt}-sofar-hyd-ep.yaml <HA-CONFIG-FOLDER>
    ```

2. Add the following to your `configuration.yaml` to include it.

    ```bash
    mqtt: !include mqtt-sofar-hyd-ep.yaml
    automation sofar: !include automations-sofar-hyd-ep.yaml

    input_select:
      sofar_energy_storage_mode:
        name: Sofar Energy Storage Mode
        options:
          - "Self use"
          - "Time of use"
          - "Timing mode"
          - "Passive mode"
          - "Peak cut mode"
        icon: mdi:home-battery
      sofar_desired_power:
        name: Sofar Desired Power (-discharge/+charge)
        options:
          - "-5000"
          - "-4500"
          - "-4000"
          - "-3500"
          - "-3000"
          - "-2500"
          - "-2000"
          - "-1500"
          - "-1000"
          - "-500"
          - "0"
          - "500"
          - "1000"
          - "1500"
          - "2000"
          - "2500"
          - "3000"
          - "3500"
          - "4000"
          - "4500"
          - "5000"
        initial: "0"
        icon: mdi:battery-charging
    ```

1. Restart/Reload home assistant


## Home Assistant Notifications

Below are some notifications that you might find useful to keep an eye on your Sofar inverter and Batteries.

### Notify on Sofar mode change

```yaml
alias: Notify on Sofar mode change
description: ""
trigger:
  - platform: state
    entity_id:
      - sensor.sofar_mode
condition: []
action:
  - service: notify.mobile_app_device
    data:
      title: Sofar mode has changed
      message: "{{ states('sensor.sofar_mode') }}"
      data:
        channel: Sofar Mode
        ttl: 0
        priority: high
        importance: high
        vibrationPattern: 1, 1, 1, 1, 1
        ledColor: red
        alert_once: true
        notification_icon: mdi:alert-circle
mode: single
```

### Notify on Sofar SOC change

```yaml
alias: Notify on Sofar SOC change
description: ""
trigger:
  - platform: state
    entity_id:
      - sensor.sofar_battery_soc
condition: []
action:
  - service: notify.mobile_app_device
    data:
      title: Sofar Battery
      message: "SOC: {{ states('sensor.sofar_battery_soc')}}%"
      data:
        channel: Sofar Battery
        persistent: true
        notification_icon: mdi:battery-charging-outline
        importance: low
        tag: persistent
mode: single
```

### Notify when Sofar Inverter State changes

```yaml
alias: Notify when Sofar Inverter State changes
description: ""
trigger:
  - platform: state
    entity_id:
      - sensor.sofar_inverter_state
condition: []
action:
  - service: notify.mobile_app_device
    data:
      title: Sofar mode has changed
      message: "{{ states('sensor.sofar_mode') }}"
      data:
        channel: Sofar Mode
        ttl: 0
        priority: high
        importance: high
        vibrationPattern: 1, 1, 1, 1, 1
        ledColor: red
        alert_once: true
        notification_icon: mdi:alert-circle
mode: single
```

### Notify when Sofar data has not changed

```yaml
alias: Notify when Sofar data has not changed
description: ""
trigger:
  - platform: template
    value_template: >-
      {{ now() - states.sensor.sofar_house_consumption_now.last_changed >=
      timedelta (minutes=10) }}
action:
  - service: notify.mobile_app_device
    data:
      title: Sofar data is stale
      message: "{{ states.sensor.sofar_house_consumption_now.last_changed }}"
      data:
        channel: Sofar Stale
        importance: high
        vibrationPattern: 100, 1000, 100, 1000, 100
        ledColor: red
        alert_once: true
        notification_icon: mdi:alert-circle
mode: single
```