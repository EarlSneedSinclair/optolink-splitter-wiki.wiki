### Version 1.1.0.1
- buffered csv writing implemented
  - cmd 'FlushCsv' (TCP) for immediate writing
  - buffer_to_write added to settings_ini
- receive_fullraw() enhanced (read_all, sleep 1ms->5ms)

11.05.2024


## Version 1.1.0.0
Support of reading 1-wire bus sensors implemented.

E.g. cheap an nearly zero-effort measuring/logging of additional temperatures possible.

Currently DS18B20 (Temperature) and DS2423 (4-Channel Counter) supported. Easy to expand.

Address not used by Optolink to be selected and entry in settings_ini.w1sensors dict to be added.

No scaling, byte len or signed used (everything done in read_w1sensor function)

04.05.2024

### Version 1.1.0.1

vitolog bug fix (module referece corrected)

06.05.2024