# Optolink Splitter – Command Syntax Overview  

This document provides a detailed overview of the **command syntax** used in the Optolink Splitter.  
It covers the configuration of **polling items**, the structure of **MQTT & TCP/IP requests**, and the usage of the **ByteBit Filter**.  

## Table of Contents  

- [Polling Items in `settings.ini`](#command-syntax-for-polling-items-in-settings_ini)  
- [MQTT & TCP/IP Command Syntax](#command-syntax-for-requests-via-mqtt-and-tcpip)  
- [Responses to Requests](#response-to-requests)  
- [ByteBit Filter](#bytebit-filter)  

---

# Command Syntax for Polling Items in `settings.ini`  

`poll_items` is a list of tuples where poll items can be added.  

These items are polled cyclically (frequency is defined as `poll_interval`) and are published to the MQTT broker and/or written to the Viessdata CSV.

## Entry (Tuple) Format  

`(<name>, <address>, <length> [, <scale/type> [, <signed>]])`

### Name  

**Type:** `string`  
Defines the name of the datapoint, which is published to MQTT as `{dpname}`.  

### Address  

**Type:** `int`  
Specifies the address used to read the datapoint value. Can be entered as **hex** (leading `0x`) or **decimal**.  

### Length  

**Type:** `int`  
Specifies the number of bytes to be read.  

### Scale/Type  

**Type:** `int`, `float`, or `string` (optional)  
If omitted, the value is returned as a hex byte string without leading `0x`.  

- **If a number (int, float) is provided:**  
  The read data is multiplied by the given scale value.  

- **If a string is provided:**  
  The following options are supported:  
  - `'raw'` → Returns the value as a hex byte string without leading `0x`.  
  - `'vdatetime'` → **Viessmann date/time format (used in Vitodens systems).**  
  - `'unixtime'` → Interprets bytes as a Unix timestamp.  
  - `'utf8'` → Interprets bytes as a UTF-8 string.  
  - `'b:<startbyte>[:<lastbyte>[:<mask>:[<endian>]]]'` → ByteBit Filter (see [ByteBit Filter](#bytebit-filter)).  

If the **ByteBit Filter** is used, the item tuple format extends to:  
`(<name>, <address>, <length>, <ByteBitFilter> [, <scale/type> [, <signed>]])`

## Examples

    ("AussenTemp", 0x0800, 2, 0.1, True),
    ("Betriebsstunden", 0x08A7, 4, 2.7777778e-4, False),  # 1/3600

    ("Frostgefahr, aktuelle RTS etc", 0x2500, 22, 'b:0:21::raw'),
    ("Frostgefahr", 0x2500, 22, 'b:16:16::raw'),
    ("RTS_akt", 0x2500, 22, 'b:12:13', 0.1, False),

    ("DeviceIdent", 0xf8, 8),
    ("DeviceIdent", 248, 8),

    (50, "cop", 0x1680, 1, 0.1),

---

# Command Syntax for Requests via MQTT and TCP/IP  

These commands allow reading and writing values from/to the **Optolink** device.  
Commands are formatted as strings, where items/parts are separated by `;`.  

- **No additional quotes (`'` or `"`)** are needed.  
- **Whitespace and line breaks** are automatically removed upon reception.  

### ⚠ Important Note for TCP/IP Connections  
When using **PuTTY** or similar software for a TCP/IP connection, the session **must be closed by sending**  
`exit`
as a string. PuTTY does not appear to send the **FIN flag** to properly terminate the session when closing.  

## Read Requests  

**Format:**  
`<command>; <address>; <length> [; <scale/type> [; signed]]`

### Command  

- `read` (or short `r`)  

### Address, Length, Scale, Signed  

Same as for **Polling Items** (see [here](#command-syntax-for-polling-items-in-settings_ini)).  

## Write Requests (Value)  

**Format:**  
`<command>; <address>; <length>; <value>`

### Command  

- `write` (or short `w`)  

### Address, Length  

Same as for **Polling Items**.  

## Write Raw Requests (hex byte string)

`<command>; <address>; <value>`

This is used to write 'complex' data points.

### command

may be `writeraw` or short `wraw`

### address

same as for polling items, see [here](https://github.com/philippoo66/optolink-splitter/wiki/010-Command-Syntax#address)


### Value  

Only **integers** are currently supported.  
- Can be entered as **hex** (with leading `0x`).  
- If using scaled values, **apply reverse scaling manually**. For example, a setpoint of 7.3, when scaled by 1/10, should be entered as 73.

---

## Write Raw Requests (Hex Byte String)  

Used for writing **complex data points**.  

**Format:**  
```
<command>; <address>; <value>
```

### Command  

- `writeraw` (or short `wraw`)  

### Address  

Same as for **Polling Items** (see [here](#command-syntax-for-polling-items-in-settings_ini)).  

### Value  

A **hex byte string** without a leading `0x`.  

## Examples  

- **Write hot water temperature setpoint:**  
  cmnd = write;0x6300;1;45
  resp: 1;25344;45

- **Write heating period (Monday 08:30-13:00):**  
  cmnd = writeraw;0x2000;4368FFFFFFFFFFFF
  resp: 1;8192;4368FFFFFFFFFFFF
  

---

# Responses to Requests  

**Format:**  
`<return_code>; <address>; <value>`

### Return Code  

- `01` = Success  
- `03` = Error  
- `15` = NACK  
- `20` = Unknown B0 Error  
- `41` = STX Error  
- `AA` = Handle Lost  
- `FD` = Packet Length Error  
- `FE` = CRC Error  
- `FF` = Timeout  

**Error Data (Providing details in case of Code `03` - Error Message):**  
- `0x01` → Invalid address  
- `0x04` → Invalid length  
- `0x21` → Value out of bounds  

Writing to a **read-only value** is ignored (no error returned).  

### Address  

The address of the requested datapoint.  

### Value  

The requested (or written) value, or the payload data/full telegram in case of an error.  

## Examples  
  - **Read ambient temperature (scaled with sign):**
    - cmnd = read;0x0800;2;0.1;true
    - resp: 1;2048;8.2

  - **Read DeviceIdent as raw**
    - cmnd = read;0xf8;8
    - resp: 1;248;20CB1FC900000114

  - **Write hotwater temperature setpoint:**
    - cmnd = write;0x6300;1;45
    - resp: 1;25344;45

- **Read hot gas temperature (scaled):**  
  - cmnd: read;0xB40a;3;'b:0:1';0.1
  - resp: 1;0xB40A;66.4

- **Read room target temperature (scaled, unsigned):**  
  - cmnd = read;0x2500;22;'b:12:13';0.1;False
  - resp: 1;0x2500;18.0

- **Read Frostgefahr of a Vitodens (raw):**  
  - cmnd = read;0x2500;22;'b:16:16::raw'
  - resp: 1;0x2500;00

---

# ByteBit Filter  

**Format:**  
`'b:<startbyte>[:<lastbyte>[:<mask>:[<endian>]]]'`

Extracts a sub-array from the data bytes.  

- **`startbyte` → `lastbyte`** (if omitted, only `startbyte` is extracted).  
- **`mask` (optional)** → Applies a bitwise AND operation.  
  - Mask can be **decimal** or **hex** (`0x` prefix).  
- **`endian` (optional)** → Specifies byte order:  
  - `'little'` (default for non-masked values).  
  - `'big'`.  
  - `'raw'` (returns a hex byte string).  

For additional explanation, see [ByteBit Filter Details](https://github.com/philippoo66/optolink-splitter/wiki/015-ByteBit-Filter-additional-explanation).  

Examples:
  - **Read Heissgas temperature of a Vitocal (scaled)**
    - cmnd = read;0xB40a;3;'b:0:1';0.1
    - resp: 1;0xB40A;66.4

  - **Read room target temperature of a Vitodens (scaled without sign)**
    - cmnd = read;0x2500;22;'b:12:13';0.1;False
    - resp: 1;0x2500;18.0

  - **Read Frostgefahr of a Vitodens (scaled without sign)**
    - cmnd = read;0x2500;22;'b:16:16::raw'
    - resp: 1;0x2500;00