# Command Syntax for polling items in settings_ini

`poll_items` is a list of tuples where you could add your poll items to. 

These items get polled cyclicly (frequency: `poll_interval`) and get published to MQTT broker and/or written to Viessdata csv.

## Entry (tuple):

`(<name>, <address>, <length> [, <scale/type> [, signed]])`

### name

type: string
 
is the name of the datapoint which will get published to MQTT as `{dpname}`.

### address

type: int

is the address used to read the datapoint data/value. Can get entered as hex (leading '0x') or decimal.

### scale/type

parameter is optional. If ommitted value will get returned as hex byte string without leading '0x'.

type: This parameter can be a number (int, float) or a string. 

* In this case of **numerically** the read data will get mutiplied by the given scale value.

* If this parameter is a **string**, the following options are implemented:

**`'raw'`**

value will get returned as hex byte string without leading '0x'.

**`'b:<startbyte>[:<lastbyte>[:<mask>:[<endian>]]]'`**

ByteBit Filter: see [here](https://github.com/philippoo66/optolink-splitter/wiki/Command-Syntax#bytebit-filter)


### signed

type: bool

defines if nummerical data will get converted signed or unsigned.


## Examples

    ("AussenTemp", 0x0800, 2, 0.1, True),
    ("Betriebsstunden", 0x08A7, 4, 2.7777778e-4, False),  # 1/3600

    ("Frostgefahr, aktuelle RTS etc", 0x2500, 22, 'b:0:21::raw'),
    ("Frostgefahr", 0x2500, 22, 'b:16:16::raw'),
    ("RTS_akt", 0x2500, 22, 'b:12:13', 0.1, False),

    ("DeviceIdent", 0xf8, 8),
    ("DeviceIdent", 248, 8),


# ByteBit Filter

`'b:<startbyte>[:<lastbyte>[:<mask>:[<endian>]]]'`

a sub-array of the data bytes starting at `starbyte` to `lastbyte` gets picked. 

if `mask` is given (else missing or empty string) the mask gets applied (bit-wise AND junction) to the picked sub-array. mask can be decimal or hex (leading '0x') integer.

`endian` might be 'little', 'big', 'raw'. If missing, little is default for non-masked values, raw is default if mask is given. 'raw' causes data being returned as hex byte string without leading '0x'.