# ByteBit Filter – Detailed Explanation  

The **ByteBit filter** allows extracting specific byte sequences from raw data and applying transformations such as scaling or bitwise operations.  
This mechanism is particularly useful for decoding sensor values and status flags from multi-byte data structures.  

## Example: Extracting Temperature Data  

The following example demonstrates how to process data from the sensor **"WW Temperatur Oben (01CD)"**.  

To interpret the first two bytes as a signed decimal number (`x0,1`), the following configuration is used:  
```python
("WW Temperatur Oben (01CD)", 0x01CD, 3, 'b:0:1', 0.1, True)
```
The syntax `'b:<first>:<last>'` defines the byte range to extract. In this case, `'b:0:1'` selects the first two bytes.  

### Applying a Bitmask  

A bitmask can be applied to extract specific flags from the data.  
In the third byte, the following bits may encode sensor status information:  
- **Bit 4 (Bit index 3, `2^3=8`)**: Indicates a **sensor short circuit**  
- **Bit 5 (Bit index 4, `2^4=16`)**: Indicates a **sensor wire break**  

The corresponding configuration is:  
```python
("WW Temperatur Oben (01CD) Sensor Fehler", 0x01CD, 3, 'b:2:2:24', 1)
```
- A **sensor short circuit** results in a value of `8`.  
- A **sensor wire break** results in a value of `16`.  
- If neither condition applies, the output is `0`, regardless of the state of the other 6 bits.  

### Efficient Data Processing  

When defining multiple evaluations for the same data point, the system can optimize data reads. In the following example , the data point is **read only once** but evaluated multiple times, reducing redundant reads.

```python
("WW Temperatur Oben (01CD)", 0x01CD, 3, 'b:0:1', 0.1, True),
("WW Temperatur Oben (01CD) Sensor Fehler", 0x01CD, 3, 'b:2:2:24'),
```


### Example Interpretation of a raw value `af0140`  

To illustrate the data processing, consider the raw value **`af0140`** returned for register `0x01CD`.  

- **First two bytes**: `af 01` (Little Endian) → `0x01af` → **Decimal 431** → **43.1°C**  
  - The expected output is achieved using:  
    ```python
    ("WW Temperatur Oben (01CD)", 0x01CD, 3, 'b:0:1', 0.1, True)
    ```
  - Signed or unsigned representation is not relevant for domestic hot water temperature values.  

- **Last byte**: `40` → **Binary `01000000`**  
  - **Bit 6 is set** (indexing from 0).  
  - Without additional documentation, the exact meaning remains uncertain. This bit may indicate **sensor presence or configuration status**.  
