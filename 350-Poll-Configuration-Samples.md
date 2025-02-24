**⚠️ Note: Work in Progress**

# Poll Configuration Collection (Please Contribute!)

This is a collection of **poll configurations currently active among
our users**. Feel free to add your **tested** configuration!

`homeassistant_entities.json` files are intended for use with the
`create_entities.py` script, which generates Home Assistant entities
based on the corresponding `poll_list.py`. See details in the
[Wiki](https://github.com/philippoo66/optolink-splitter/wiki/210-Home-Assistant-Integration-of-Optolink%E2%80%90Splitter).

_**Always name or rename files by adding or removing the `.txt`
extension, as `.py` and `.json` files are not supported.**_


# Table of Contents
- [Vitocal Heatpumps](#vitocal-heatpumps)
  - [Vitocal Monobloc Air-source heatpumps (Vitocal xxx-A)](#vitocal-monobloc-air-source-heatpumps-vitocal-xxx-a)
    - [Vitocal 200-A AWO-E-AC 201.A16 @lellem](#vitocal-200-a-awo-e-ac-201a16-lellem)
  - [Vitocal Split Air-source heatpumps (Vitocal xxx-S)](#vitocal-split-air-source-heatpumps-vitocal-xxx-s)
    - [Vitocal 222-S AWBT-E-AC 221.C16 mit Vitovent 200-W H22S A300 @ChrisOertel](#vitocal-222-s-awbt-e-ac-221c16-mit-vitovent-200-w-h22s-a300-chrisoertel)
    - [Vitocal 200-S AWB-E-AC 201.D16 @EarlSneedSinclair](#vitocal-200-s-awb-e-ac-201d16-earlsneedsinclair)
  - [Vitocal Ground-source heatpumps (Vitocal xxx-G)](#vitocal-ground-source-heatpumps-vitocal-xxx-g)
    - [Vitocal 300-G BWC 301.C16 of @FransOv](#vitocal-300-g-bwc-301c16-of-fransov)
- [Vitocaldens Hybrid Heaters](#vitocaldens-hybrid-heaters)
  - [Vitocaldens 222-F A.26 of @floh2307](#vitocaldens-222-f-a26-of-floh2307)
- [Vitodens & Vitocrossal Gas Heaters](#vitodens--vitocrossal-gas-heaters)
  - [Vitodens 200](#vitodens-200)
  - [Vitodens 300](#vitodens-300)
    - [Vitodens 300-W B3HB 19kW of @philippoo66](#vitodens-300-w-b3hb-19kw-of-philippoo66)
  - [Vitocrossal](#vitocrossal)


***


# Vitocal Heatpumps
## Vitocal Monobloc Air-source heatpumps (Vitocal xxx-A)
Vitotronic 200 WO1C (CU401B_A)

### Vitocal 200-A AWO-E-AC 201.A16 @lellem
device-ID: 0x00F8;204d01410000050a -> WO1C-Rev.C

- 1 Heating circuit (HK2) & domastic hot water
- Hybrid buffer cylinder 300L dhw & 100L heating + heating water mixer 
- outside temperature controlled
- 160m² living space with underfloor & wall heating, partially insulated (no exterior insulation), 60cm sandstone masonry
- single room temperature controlled with controme
 
[poll_list.py.txt](https://github.com/user-attachments/files/18707838/poll_list.py.txt)

Description for home assistent integration coming soon, _still testing_

## Vitocal Split Air-source heatpumps (Vitocal xxx-S)
Vitotronic 200 WO1C (CU401B_S)

### Vitocal 222-S AWBT-E-AC 221.C16 mit Vitovent 200-W H22S A300 @ChrisOertel
device-ID: 204d01430000050c

1 heating circuit, domestic hot water storage attached

Connect via MQTT with ioBroker

[poll_list.py.txt](https://github.com/user-attachments/files/18719600/poll_list.py.txt)

The polling list contains a test area with data points that provide values, but for which I am still looking for the correct value to read, or for which I have not yet found a correspondence on the device.

### Vitocal Vitocal 200-S AWB-E-AC 201.D16 @EarlSneedSinclair
device-ID: 204d01440000050d

1 heating circuit for underfloor heating, heating buffer cylinder, seperate domestic hot water storage tank

[poll_list.py.txt](https://github.com/user-attachments/files/18942029/poll_list.py.txt)

[homeassistant_entities.json.txt](https://github.com/user-attachments/files/18942033/homeassistant_entities.json.txt)

## Vitocal Ground-source heatpumps (Vitocal xxx-G)
Vitotronic 200 WO1C (CU401B_G) 
### Vitocal 300-G BWC 301.C16 of @FransOv
device-ID: 0x00F8;204B01460000050F

3x 120 meter vertical ground collectors

2 Heating circuits: HK1 House: Radiators only, HK2 Office: Underfloor heating

Natural Cooling: NC-Box

Domestic hot water supplied by separate air-source heatpump

With the items in the polling list a Lovelace Picture elements card can be populated. Note that the NC-Box is attached in a non-standard way - between heatpump and buffer - and will not function without an extra relay for the circulation pumps of the heating circuits.

<a href="https://github.com/user-attachments/assets/0b87f133-3285-4cb5-871c-87c66598d42d"><img src="https://github.com/user-attachments/assets/0b87f133-3285-4cb5-871c-87c66598d42d" width="300"></a>


[poll_list.py.txt](https://github.com/user-attachments/files/18425009/poll_list.py.txt)

[entities.json.txt](https://github.com/user-attachments/files/18428692/entities.json.txt)


# Vitocaldens Hybrid Heaters 

### Vitocaldens 222-F A.26 of @floh2307
device-ID f8: 204d 0411 0000 0442, f0: 01; CU401B_S

1 heating circuit for underfloor heating without mixer, eebus attached vitocharge VX3,  Air Well Außeneinheit


[poll_list.py.txt](https://github.com/user-attachments/files/18378668/poll_list.py.txt)

# Vitodens & Vitocrossal Gas Heaters
## Vitodens 200
## Vitodens 300
### Vitodens 300-W B3HB 19kW of @philippoo66
device-ID f8: 20CB 1FC9 0000 0114, f0: 01; VScotHO1_200_01

1 heating circuit, domestic hot water storage attached, two additional 1-Wire-Sensors (return flow temp, DHW storage top temp)

[poll_list.py.txt](https://github.com/user-attachments/files/18377993/poll_list.py.txt)

 
## Vitocrossal