# **SaveVault**  
### *RFID‑Based Persistent Save‑State System for Retro Consoles and Arcade Cabinets*  
**Author:** Justin Fletchall  
**License:** CERN‑OHL‑P (Permissive)

---

## **Overview**

SaveVault is a hardware‑software system that brings modern save‑state continuity to classic consoles and arcade cabinets. Using a small adapter that emulates original memory‑card hardware and an RFID/NFC identity token, players can tap in, load their personal save data, play, and walk away — with progress automatically synced to a local server.

No console modifications.  
No custom firmware for systems.  
No passwords or menus.  
Just tap‑to‑play.

---

## **How It Works**

### **1. RFID/NFC Identity**
Players carry a simple RFID/NFC bracelet or token.  
A tap identifies the player and selects their save folder.

### **2. SaveVault Adapter**
A console‑specific adapter plugs into the memory‑card slot and behaves exactly like an original card. Internally it contains:

- RP2040/ESP32‑class microcontroller  
- SD or flash buffer  
- Wi‑Fi/Ethernet module  
- RFID/NFC reader  
- Status LEDs  

The console sees a normal memory card.  
The adapter handles the magic.

### **3. Local SaveVault Server**
A small NAS‑style server stores all player save images:

