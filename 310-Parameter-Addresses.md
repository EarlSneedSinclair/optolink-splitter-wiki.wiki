# Finding the Correct Parameter Addresses  

Finding the correct **parameter addresses** is the most time-consuming task when interfacing with **Optolink**.  
There are several repositories available, but **most are incomplete, outdated, or contain errors**.  

A **fairly complete source** is the **Viessmann Vitosoft program database**.  
However, even this **database is not fully complete** and **contains some errors**.  

---

## 📂 Accessing the Vitosoft Database  

The **Vitosoft database** is a **Microsoft SQL** database.  
It can be accessed using **Microsoft SQL Server Management Studio (SSMS)**.  

To retrieve a **list of parameter addresses** and related information for a specific **device type**, use the following SQL query:  

```sql
SELECT 
  dp.Address AS Model, 
  et.Address AS Parameter, 
  SUBSTRING(et.address, CHARINDEX('~', et.address) + 1, 6) AS Address, 
  et.Conversion, 
  CASE et.Type 
    WHEN 1 THEN 'R' 
    WHEN 2 THEN 'R' 
    WHEN 3 THEN 'R/W' 
    ELSE '' 
  END AS ReadWrite,
  ete.ByteLength, 
  et.DefaultValue, 
  ev.Unit, 
  ev.Stepping, 
  ev.DataType, 
  ev.ValuePrecision, 
  ev.LowerBorder, 
  ev.UpperBorder, 
  STRING_AGG(ev.EnumAddressValue, ',') WITHIN GROUP (ORDER BY ev.EnumAddressValue ASC) AS 'Values', 
  STRING_AGG(ev.Description, ',') WITHIN GROUP (ORDER BY ev.EnumAddressValue ASC) AS 'Descriptions'
FROM ecnDeviceTypeDataPointTypeLink dev 
JOIN ecnDatapointType dp ON dev.DataPointTypeId = dp.Id 
JOIN ecnDataPointTypeEventTypeLink dpe ON dp.Id = dpe.DataPointTypeId
JOIN ecnEventType et ON et.Id = dpe.EventTypeId
LEFT OUTER JOIN ecnEventTypeEventValueTypeLink etvl ON etvl.EventTypeId = et.Id
LEFT OUTER JOIN ecnEventValueType ev ON etvl.EventValueId = ev.Id
LEFT OUTER JOIN [vsmEventTypeExtension] ete ON ete.EventTypeId = et.Id
WHERE dp.Address = 'XXXXX'
GROUP BY 
  et.Address, dp.Address,
  SUBSTRING(et.address, CHARINDEX('~', et.address) + 1, 6),
  et.Conversion, 
  CASE et.Type 
    WHEN 1 THEN 'R' 
    WHEN 2 THEN 'R' 
    WHEN 3 THEN 'R/W' 
    ELSE '' 
  END,
  ete.ByteLength, 
  et.DefaultValue, 
  ev.Unit, 
  ev.Stepping, 
  ev.DataType, 
  ev.ValuePrecision, 
  ev.LowerBorder, 
  ev.UpperBorder
ORDER BY Address;
```

🔹 **Replace `XXXXX`** with the value of **`ecnDatapointType.Address`** for your system.  

---

## 📊 Pre-Exported Excel File  

An **Excel file from the Vitosoft application** is available, covering a **selection of Viessmann heating systems**.  
It includes the **`ecnDatapointType` table** and **query results** for various Viessmann models.  

📂 **Download:**  
[Viessmann.Parameter.Adresses.xlsx](https://github.com/user-attachments/files/18704533/Viessmann.Parameter.Adresses.xlsx)  


_Alternatively, see polling lists shared by other users:  _
🔗 [Polling List Samples](https://github.com/philippoo66/optolink-splitter/wiki/350-Poll-Configuration-Samples)  
