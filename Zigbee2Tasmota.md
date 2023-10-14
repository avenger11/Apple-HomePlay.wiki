# Hardware

* ZB-GW03 Tasmota- MQTT pre-install

# Setup Zigbee Coordinator

### Channel 25

    zbconfig {"channel":25}

[Tasmota command zigbee](https://tasmota.github.io/docs/Commands/#zigbee)

### Switch Off Wifi

> In my use case no need for wifi

`0 = disable Wi-Fi`
`1 = enable Wi-Fi (default)`

ESP8266 only:

`2 = Wi-Fi mode 802.11b`
`3 = Wi-Fi mode 802.11b/g`
`4 = Wi-Fi mode 802.11b/g/n`

When wifi is Off it is always returned On after a restart except for a wake-up from deepsleep.

    wifi 0

[Tasmota command wifi](https://tasmota.github.io/docs/Commands/#wi-fi)


### Option to activate

This is the list of option to activate to ensure everything work.

| Command | Parameters | Comment |
| ------- | ---------- | ----------- |
| `SetOptions83 1` | Uses Zigbee device friendly name instead of 16 bits short addresses as JSON key when <br> reporting values and commands <br> `0` = JSON key as short address <br> `1` = JSON key as friendly name | |
| `SetOption112 1` | `0` = (default) <br> `1` = use friendly name in Zigbee topic | |
| `SensorRetain 1` | `0` = disable use of sensor MQTT retain flag (default) <br> `1` = enable MQTT retain flag on message tele/%topic%/SENSOR | If this is not set when HA restart <br> the sensor state will be unavailable <br> until the sensor send an update |


# Setup Zigbee Device

Renaming a device make it easier to identify it when looking at the mqtt data raw.

    zbname <device>,<name>

Sets or reads the Zigbee device friendly name (up to 32 characters).

`<device>,<name>` sets the new friendly name

`<device>, (empty name)` clears the friendly name

`<device>` displays the current friendly name

Also see [SetOption83 1](https://tasmota.github.io/docs/Commands/#setoption83) to enable friendly names as JSON keys instead of ShortAddr.

# Setup Home Assistant YAML

> configuration listed per item, this method is considered as best pratice

    mqtt:
     - {domain}:
       name: ""
       ...
     - {domain}:
       name: ""
       ...


> The following is an example for the aqara water leak sensor

    mqtt:
    # +----------------------------------------------------------------------------+
    # | Definition of the water sensor for the washing machine                     |
    # +----------------------------------------------------------------------------+
      - binary_sensor:
        unique_id: WaterSensor.WashingMachine_state
        name: "Water Sensor"
        state_topic: "tele/ZbBridge/WaterSensor.WashingMachine/SENSOR"
        value_template: "{{ value_json['ZbReceived']['WaterSensor.WashingMachine']['Water'] }}"
        payload_on: 1
        payload_off: 0
        qos: 0
        availability_topic: "tele/ZbBridge/LWT"
        payload_available: "Online"
        payload_not_available: "Offline"
        device_class: "moisture"
        device:
          identifiers: "0xF268"
          manufacturer: "Aqara"
          model: "lumi.sensor_wleak"
          via_device: "Zigbee Bridge Tasmota"
          name: "WaterSensor.BasementWashingMachine"
        icon: mdi:water

      - sensor:
        unique_id: WaterSensor.WashingMachine_battery
        name: "Battery"
        state_topic: "tele/ZbBridge/WaterSensor.WashingMachine/SENSOR"
        value_template: "{{ value_json['ZbReceived']['WaterSensor.WashingMachine']['BatteryPercentage'] }}"
        unit_of_measurement: "%"
        qos: 0
        device_class: battery
        device:
          identifiers: "0xF268"
          manufacturer: "Aqara"
          model: "lumi.sensor_wleak"
          via_device: "Zigbee Bridge Tasmota"
          name: "WaterSensor.BasementWashingMachine"
        icon: mdi:battery
        entity_category: 'diagnostic'


# Use with Zigbee2MQTT

go into Configuration other and change the template by 

`{"NAME":"ZHA-bridge","GPIO":[0,0,5472,0,5504,0,0,0,5793,5792,320,544,5536,0,5600,0,0,0,0,5568,0,0,0,0,0,0,0,0,608,640,32,0,0,0,0,0],"FLAG":0,"BASE":1}`

Then start the TCP server with the command:

`Rule1 ON System#Boot do TCPStart 8888 endon`

Restart


# Useful links

[Use Zigbee2MQTT](https://zigbee.blakadder.com/Sonoff_ZBBridge.html)

[how-to-use-zigbee2tasmota-with-home-assistant](https://thehelpfulidiot.com/how-to-use-zigbee2tasmota-with-home-assistant)

[adding-an-mqtt-device-to-home-assistant](https://stevessmarthomeguide.com/adding-an-mqtt-device-to-home-assistant/)
