# Version Log  

---

## **Version 1.2.0.0** *(23.01.2025)*  
- `poll_list` now possible as **poll_list.py** file:  
  - If `poll_list.py` exists in the working directory, poll list items are taken from there, otherwise from `settings_ini`.  
  - `c_polllist` introduced for handling this.  
- **PollCycle** option implemented to poll an item only every *x-th* cycle:  
  - If the first list item of a poll item is an `int`, it is used as `PollCycle`.  
- `olbreath` time is now **configurable** (`olbreath` in `settings_ini`).  
- `c_logging` introduced for `vitolog`.  

---

## **Version 1.1.0.1** *(11.05.2024)*  
- **Buffered CSV writing implemented**:  
  - New **TCP command**: `FlushCsv` for **immediate writing**.  
  - `buffer_to_write` option added to `settings_ini`.  
- **Enhancements in `receive_fullraw()`**:  
  - `read_all` improved.  
  - Sleep time increased from **1ms → 5ms** for stability.  

---

## **Version 1.1.0.0** *(04.05.2024)*  
- **Support for reading 1-Wire bus sensors implemented**.  
  - Enables **cheap & easy** temperature measurement/logging.  
  - Currently supports **DS18B20 (Temperature)** & **DS2423 (4-Channel Counter)**.  
  - Simple expansion possible.  
- **Configuration**:  
  - Address **not used** by Optolink must be selected.  
  - Entry added to `settings_ini.w1sensors` dictionary.  
- **Processing**:  
  - No scaling, byte length, or signed conversion needed.  
  - All handled inside `read_w1sensor()` function.  

---

## **Version 1.1.0.1** *(06.05.2024)*  
- **Bug fix:** `vitolog` module reference corrected.  

---