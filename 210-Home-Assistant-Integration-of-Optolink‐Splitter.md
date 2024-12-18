As Optolink-Splitter makes use of MQTT it is relatively easy to integrate it with Home Assistant or any other Smart Home system for that matter. Determining which datapoints are most relevant, and accessible, for your use is the most difficult part.

Integrating with Home Assistant can be done by defining the sensors and controls in the configuration file under the mqtt: heading and the binary_sensor:, sensor:, switch: and climate: sub-headings. This is the most basic way, but not very user friendly, as YAML formatting is quit strict and access to the configuration folder .homeassistant is not always guaranteed.
A more user-friendly way is by MQTT Discovery: describing the entities in the json payload of a homeassistant/domain/id/config message. Main disadvantage of this way is that you get no feedback whatsoever. A faulty json payload will just be ignored. Also manually describing each entity in the payload section of an mqtt client is a sure way of making typos.

A better way is to describe the entities in a file and have a program create the discovery messages from this file. A small Pyhton program that can do this is below:
```python
# "mqtt_base_topic": topic that is read from the optolink-splitter
# "mqtt_publishing_topic": topic in which the entity will be published in homeassistant
# "dp_prefix": added to object_id" and "unique_id" in value of the entity config
#
# MQTT publishing in Homeassistant:
#    Topic: 
#    homeassistant/[domain]/{mqtt_publishing_topic}/config
#    Value:
#    {"object_id": "{dp_prefix}{name}", "unique_id": "{dp_prefix}[name(converted)]", "device": [...] , "availability_topic": "{mqtt_base_topic}/LWT", "state_topic": "{mqtt_base_topic}/[name(converted)]", "name": "[name]", [...]}

import json
import re
import mqtt_util
import time


def Create_Entities():
    with open("vitocal.json") as js:
        ha_ent = json.load(js)
        js.close()
    mqtt_util.connect_mqtt()
    
    mqtt_base_topic = ha_ent.get("mqtt_base_topic", "")
    mqtt_publishing_topic = ha_ent.get("mqtt_publishing_topic", "")
    dp_prefix = ha_ent.get("dp_prefix", "")
    
    ## Print out all prefix information
    print(f"\nPrefix information \n  mqtt_base_topic: {mqtt_base_topic} \n  mqtt_publishing_topic: {mqtt_publishing_topic} \n  dp_prefix: {dp_prefix}")
    ## Print out all datapoints and their name conversions
    print("\nAll generated IDs from Entities")
    for entity in ha_ent["datapoints"]:
        id = re.sub(r"[^0-9a-zA-Z]+", "_", entity["name"]).lower()
        print(f"  ID: {id} / Entity: {entity['name']}")
    print("\n\n")
    

    
    for entity in ha_ent["datapoints"]:
        id = re.sub(r"[^0-9a-zA-Z]+", "_", entity["name"]).lower()
        config = {
            "object_id": ha_ent["dp_prefix"] + id,
            "unique_id": ha_ent["dp_prefix"] + id,
            "device": ha_ent["device"],
            "availability_topic": ha_ent['mqtt_base_topic'] + "LWT"
        }
        
        if entity["domain"] != "climate":
            config["state_topic"] = ha_ent["mqtt_base_topic"] + id
        
        for key, value in entity.items():
            if key != "domain":
                if key.endswith("_topic"):
                    config[key] = ha_ent["mqtt_base_topic"] + value
                else:
                    config[key] = value

        
        ## MQTT-Publishing
        mqtt_util.mqtt_client.publish(
            f"homeassistant/{entity['domain']}/{mqtt_publishing_topic}/{id}/config",
            json.dumps(config),
            retain=True,
        )
        
        print(f"Processed entity: {entity['name']}")
        print(f"homeassistant/{entity['domain']}/{mqtt_publishing_topic}/{id}/config")
        print(json.dumps(config))
        
        #time.sleep(3) ## Uncomment only if necessary: Might be necessary to give HA some time to process the message before the next message arrives. Can lead to MQTT disconnects and entities not being created.
   
if __name__ == "__main__":
    Create_Entities()

``` 
Drop this program in the source directory of Optolink-Splitter (it uses the mqtt_util.py to send the the discovery messages to the mqtt broker) and create a vitocal.json file with the description of the entities. An example of such a file for a Vitocal 300-G heatpump is:
```json
{
    "mqtt_base_topic": "vitocal/",
    "mqtt_publishing_topic": "vitocal",
    "dp_prefix": "vitocal_",
    "device": {
        "identifiers": [
            "Vitotronic_WO1C"
        ],
        "name": "Vitocal",
        "model": "Vitocal 300G",
        "manufacturer": "Viessmann"
    },
    "device_short": {
        "identifiers": [
            "Vitotronic_WO1C"
        ]
    },
    "datapoints": [
        {
            "domain": "binary_sensor",
            "name": "Error",
            "icon": "mdi:alert-circle",
            "payload_on": "1",
            "payload_off": "0"
        },
        {
            "domain": "binary_sensor",
            "name": "NC Cooling",
            "icon": "mdi:snowflake",
            "payload_on": "1",
            "payload_off": "0"
        },
        {
            "domain": "binary_sensor",
            "name": "HK1 Pump",
            "icon": "mdi:pump",
            "payload_on": "1",
            "payload_off": "0",
            "value_template": "{{ value if states(\"binary_sensor.vitocal_nc_cooling\")==\"off\" else \"1\" }}"
        },
        {
            "domain": "binary_sensor",
            "name": "HK2 Pump",
            "icon": "mdi:pump",
            "payload_on": "1",
            "payload_off": "0",
            "value_template": "{{ value if states(\"binary_sensor.vitocal_nc_cooling\")==\"off\" else \"1\" }}"
        },
        {
            "domain": "sensor",
            "name": "COP",
            "unit_of_measurement": "x",
            "icon": "mdi:multiplication"
        },
        {
            "domain": "sensor",
            "name": "Thermal Energy",
            "unit_of_measurement": "kWh",
            "icon": "mdi:meter-electric"
        },
        {
            "domain": "sensor",
            "name": "Electrical Energy",
            "unit_of_measurement": "kWh",
            "icon": "mdi:meter-electric"
        },
        {
            "domain": "sensor",
            "name": "Thermal Power",
            "unit_of_measurement": "W",
            "icon": "mdi:flash"
        },
        {
            "domain": "sensor",
            "name": "Electrical Power",
            "unit_of_measurement": "W",
            "icon": "mdi:flash"
        },
        {
            "domain": "sensor",
            "name": "Outside Temperature",
            "unit_of_measurement": "Â°C",
            "icon": "mdi:thermometer-lines"
        },
        {
            "domain": "sensor",
            "name": "Compressor",
            "unit_of_measurement": "%",
            "icon": "mdi:heat-pump-outline"
        },
        {
            "domain": "sensor",
            "name": "Primary Pump",
            "unit_of_measurement": "%",
            "icon": "mdi:pump"
        },
        {
            "domain": "sensor",
            "name": "Secondary Pump",
            "unit_of_measurement": "%",
            "icon": "mdi:pump"
        },
        {
            "domain": "sensor",
            "name": "Primary Supply Temperature",
            "unit_of_measurement": "Â°C",
            "icon": "mdi:thermometer-lines"
        },
        {
            "domain": "sensor",
            "name": "Primary Return Temperature",
            "unit_of_measurement": "Â°C",
            "icon": "mdi:thermometer-lines"
        },
        {
            "domain": "sensor",
            "name": "Secondary Supply Temperature",
            "unit_of_measurement": "Â°C",
            "icon": "mdi:thermometer-lines"
        },
        {
            "domain": "sensor",
            "name": "Secondary Return Temperature",
            "unit_of_measurement": "Â°C",
            "icon": "mdi:thermometer-lines"
        },
        {
            "domain": "sensor",
            "name": "Buffer Temperature",
            "unit_of_measurement": "Â°C",
            "icon": "mdi:thermometer-lines"
        },
        {
            "domain": "sensor",
            "name": "HK1 Supply Temperature",
            "unit_of_measurement": "Â°C",
            "icon": "mdi:thermometer-lines"
        },
        {
            "domain": "sensor",
            "name": "HK2 Supply Temperature",
            "unit_of_measurement": "Â°C",
            "icon": "mdi:thermometer-lines"
        },
        {
            "domain": "sensor",
            "name": "Resp",
            "icon": "mdi:responsive"
        },
        {
            "domain": "text",
            "name": "Cmnd",
            "icon": "mdi:gesture-tap-button",
            "command_topic": "cmnd"
        },
        {
            "domain": "number",
            "name": "HK1 Normal Temperature",
            "unit_of_measurement": "Â°C",
            "icon": "mdi:thermometer-lines",
            "command_topic": "cmnd",
            "command_template": "{{ \"w;0x2000;2;\"~value*10 }}",
            "min": 10,
            "max": 30,
            "step": 1,
            "mode": "box",
            "optimistic": false
        },
        {
            "domain": "number",
            "name": "HK1 Reduced Temperature",
            "unit_of_measurement": "Â°C",
            "icon": "mdi:thermometer-lines",
            "command_topic": "cmnd",
            "command_template": "{{ \"w;0x2001;2;\"~value*10 }}",
            "min": 10,
            "max": 30,
            "step": 1,
            "mode": "box",
            "optimistic": false
        },
        {
            "domain": "number",
            "name": "HK1 Party Temperature",
            "unit_of_measurement": "Â°C",
            "icon": "mdi:thermometer-lines",
            "command_topic": "cmnd",
            "command_template": "{{ \"w;0x2022;2;\"~value*10 }}",
            "min": 10,
            "max": 30,
            "step": 1,
            "mode": "box",
            "optimistic": false
        },
        {
            "domain": "climate",
            "name": "HK1 Thermostat",
            "mode_command_topic": "cmnd",
            "mode_state_topic": "hk1_mode",
            "modes": [
                "off",
                "auto",
                "heat",
                "cool"
            ],
            "mode_state_template": "{% if value==\"0\" %} off {% elif value==\"2\" %} auto {% elif value==\"5\" %} heat {% elif value==\"7\" %} cool {% endif %}",
            "mode_command_template": "{% if value==\"off\" %} w;0xB000;1;0 {% elif value==\"auto\" %} w;0xB000;1;2 {% elif value==\"heat\" %} w;0xB000;1;5 {% elif value==\"cool\" %} w;0xB000;1;7 {% endif %}",
            "preset_mode_command_topic": "cmnd",
            "preset_mode_state_topic": "hk1_mode",
            "preset_modes": [
                "eco",
                "Comfort",
                "Reduced",
                "Normal",
                "Cool",
                "None"
            ],
            "preset_mode_value_template": "{% if value==\"130\" %} Eco {% elif value==\"66\" %} Comfort {% elif value==\"4\" %} Reduced {% elif value==\"5\" %} Normal {% elif value==\"7\" %} Cool {% elif value==\"0\" or value==\"2\" %} None {% endif %}",
            "preset_mode_command_template": "{% if value==\"Eco\" %} w;0xB000;1;130 {% elif value==\"Comfort\" %} w;0xB000;1;66 {% elif value==\"Reduced\" %} w;0xB000;1;4 {% elif value==\"Normal\" %} w;0xB000;1;5 {% elif value==\"Cool\" %} w;0xB000;1;7 {% elif value==\"None\" %} w;0xB000;1;2 {% endif %}",
            "temperature_state_topic": "hk1_requested_temperature",
            "current_temperature_topic": "hk1_temperature",
            "precision": 0.1
        },
        {
            "domain": "number",
            "name": "HK2 Normal Temperature",
            "unit_of_measurement": "Â°C",
            "icon": "mdi:thermometer-lines",
            "command_topic": "cmnd",
            "command_template": "{{ \"w;0x3000;2;\"~value*10 }}",
            "min": 10,
            "max": 30,
            "step": 1,
            "mode": "box",
            "optimistic": false
        },
        {
            "domain": "number",
            "name": "HK2 Reduced Temperature",
            "unit_of_measurement": "Â°C",
            "icon": "mdi:thermometer-lines",
            "command_topic": "cmnd",
            "command_template": "{{ \"w;0x3001;2;\"~value*10 }}",
            "min": 10,
            "max": 30,
            "step": 1,
            "mode": "box",
            "optimistic": false
        },
        {
            "domain": "number",
            "name": "HK2 Party Temperature",
            "unit_of_measurement": "Â°C",
            "icon": "mdi:thermometer-lines",
            "command_topic": "cmnd",
            "command_template": "{{ \"w;0x3022;2;\"~value*10 }}",
            "min": 10,
            "max": 30,
            "step": 1,
            "mode": "box",
            "optimistic": false
        },
        {
            "domain": "climate",
            "name": "HK2 Thermostat",
            "mode_command_topic": "cmnd",
            "mode_state_topic": "hk2_mode",
            "modes": [
                "off",
                "auto",
                "heat",
                "cool"
            ],
            "mode_state_template": "{% if value==\"0\" %} off {% elif value==\"2\" %} auto {% elif value==\"5\" %} heat {% elif value==\"7\" %} cool {% endif %}",
            "mode_command_template": "{% if value==\"off\" %} w;0xB001;1;0 {% elif value==\"auto\" %} w;0xB001;1;2 {% elif value==\"heat\" %} w;0xB001;1;5 {% elif value==\"cool\" %} w;0xB001;1;7 {% endif %}",
            "preset_mode_command_topic": "cmnd",
            "preset_mode_state_topic": "hk2_mode",
            "preset_modes": [
                "eco",
                "Comfort",
                "Reduced",
                "Normal",
                "Cool",
                "None"
            ],
            "preset_mode_value_template": "{% if value==\"130\" %} Eco {% elif value==\"66\" %} Comfort {% elif value==\"4\" %} Reduced {% elif value==\"5\" %} Normal {% elif value==\"7\" %} Cool {% elif value==\"0\" or value==\"2\" %} None {% endif %}",
            "preset_mode_command_template": "{% if value==\"Eco\" %} w;0xB001;1;130 {% elif value==\"Comfort\" %} w;0xB001;1;66 {% elif value==\"Reduced\" %} w;0xB001;1;4 {% elif value==\"Normal\" %} w;0xB001;1;5 {% elif value==\"Cool\" %} w;0xB001;1;7 {% elif value==\"None\" %} w;0xB001;1;2 {% endif %}",
            "temperature_state_topic": "hk2_requested_temperature",
            "current_temperature_topic": "hk2_temperature",
            "precision": 0.1
        }
    ]
}
```
If you do not supply a topic, an mqtt topic will be created by replacing all non-alphanumerics in the name by an underscore, making that lowercase and appending it to the base topic. If you do supply a topic, it is appended as-is to the base topic. The topics in this description should be kept in sync with the poll_items array defined in the settings_ini.py file of Optolink-Splitter:
```python
poll_items = [
    # (Name, DpAddr, Len, Scale/Type, Signed)

    # Tabelle fÃ¼r Vitocal 300-G
    ("error", 0x0491, 1, 1, False),
    ("outside_temperature", 0x0101, 2, 0.1, True),
    ("hk1_mode", 0xB000, 1, 1, False),			# betriebsart bit 4,5,6,7 comfort  bit 1 spar bit 0
    ("hk1_requested_temperature", 0xA406, 2, 0.01, False),
    ("hk1_normal_temperature", 0x2000, 2, 0.1, False),
    ("hk1_reduced_temperature", 0x2001, 2, 0.1, False),
    ("hk1_party_temperature", 0x2022, 2, 0.1, False),
    ("hk1_temperature", 0x0116, 2, 0.1, False),
    ("hk1_pump", 0x048D, 1, 1, False),
    ("hk1_supply_temperature", 0x010A, 2, 0.1, False),
    ("hk1_supply_target_temperature", 0x1800, 2, 0.1, False),
    ("hk2_mode", 0xB001, 1, 1, False),
    ("hk2_requested_temperature", 0xA446, 2, 0.01, False),
    ("hk2_normal_temperature", 0x3000, 2, 0.1, False),
    ("hk2_reduced_temperature", 0x3001, 2, 0.1, False),
    ("hk2_party_temperature", 0x3022, 2, 0.1, False),
    ("hk2_temperature", 0x0117, 2, 0.1, False),
    ("hk2_pump", 0x048E, 1, 1, False),
    ("hk2_supply_temperature", 0x0114, 2, 0.1, False),
    ("hk2_supply_target_temperature", 0x1801, 2, 0.1, False),
    ("buffer_temperature", 0x010B, 2, 0.1, False),
    ("nc_cooling", 0x0492, 1, 1, False),
    ("primary_supply_temperature", 0xB400, 3, 'b:0:1', 0.1, True),
    ("primary_return_temperature", 0xB401, 3, 'b:0:1', 0.1, True),
    ("secondary_supply_temperature", 0xB402, 3, 'b:0:1', 0.1, True),
    ("secondary_return_temperature", 0xB403, 3, 'b:0:1', 0.1, True),
    ("liquid_gas_temperature", 0xB404, 3, 'b:0:1', 0.1, True),
    ("evaporation_temperature", 0xB407, 3, 'b:0:1', 0.1, True),
    ("condensation_temperature", 0xB408, 3, 'b:0:1', 0.1, True),
    ("suction_gas_temperature", 0xB409, 3, 'b:0:1', 0.1, True),
    ("hot_gas_temperature", 0xB40A, 3, 'b:0:1', 0.1, True),
    ("superheating_target", 0xB40B, 3, 'b:0:1', 0.1, True),
    ("superheating", 0xB40D, 3, 'b:0:1', 0.1, True),
    ("suction_gas_pressure", 0xB410, 3, 'b:0:1', 0.1, True),
    ("hot_gas_pressure", 0xB411, 3, 'b:0:1', 0.1, True),
    ("primary_pump", 0xB420, 2, 1, False),
    ("secondary_pump", 0xB421, 2, 1, False),
    ("compressor", 0xB423, 2, 1, False),
    ("expansion_valve", 0xB424, 2, 1, False),
    ("nc_supply_temperature", 0x0119, 2, 0.1, False),
    ("nc_supply_target_temperature", 0x1804, 2, 0.1, False),
    ("thermal_energy", 0x1640, 4, 0.1, False),
    ("electrical_energy", 0x1660, 4, 0.1, False),
    ("thermal_power", 0x16A0, 4, 1, False),
    ("electrical_power", 0x16A4, 4, 1, False),
    ("cop", 0x1680, 1, 0.1, False)

]

```
Executing the program with this file will create adevice and associated entities in Home Assistant. Subsequently executing the program will update the device, there is no need to delete the device in order to change an entity.
With these entities a representation of the heatpump can be defined.

![image](https://github.com/user-attachments/assets/3a1dc3e1-ede7-4e0b-9ec8-133c15ebd795)


For most entities the description is straightforward. The climate entities however are more complex. Also, the way the Vitotronic thermostats are defined cannot be mapped one-on-one to the Home Assistant Climate entity. Most notable is the fact that changing the temperature setting in the climate entity will affect the setting of the then current profile. Temporarily changing the temperature in the Vitotronic way is by selecting either the Party or the Spar (Comfort or Eco in HA terms) preset. Also, the presets and the modes are in the Vitotronic interface accessed in the same byte. As Optolink-Splitter cannot change an individual bit, it is not possible to independently set the mode of operation and select a preset.
