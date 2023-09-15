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


### SetOption to activate

| Command | Parameters |
| ------- | ---------- |
| `SetOptions83` | Uses Zigbee device friendly name instead of 16 bits short addresses as JSON key when <br> reporting values and commands <br> `0` = JSON key as short address <br> `1` = JSON key as friendly name |
| `SetOption112` | `0` = (default) <br> `1` = use friendly name in Zigbee topic |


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


> The following is an example for a SONOFF remote switch

    mqtt:
     - sensor:
         unique_id: basement_remote_switch
         name: "Remote Switch Basement"
         state_topic: "tele/ZbBridge/basement_remote_switch/SENSOR"
         expire_after: 1 # Remove the state after 1 second
         value_template: >
           {% if value_json['ZbReceived']['0x2554']['Power'] == 2 %}
             single
           {% elif value_json['ZbReceived']['0x2554']['Power'] == 1 %}
             double
           {% else %}
             long
           {% endif %}
         qos: 0



# Useful links

[how-to-use-zigbee2tasmota-with-home-assistant](https://thehelpfulidiot.com/how-to-use-zigbee2tasmota-with-home-assistant)

[adding-an-mqtt-device-to-home-assistant](https://stevessmarthomeguide.com/adding-an-mqtt-device-to-home-assistant/)
