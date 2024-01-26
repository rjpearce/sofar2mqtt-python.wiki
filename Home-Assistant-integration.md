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