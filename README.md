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

/saves/
-/playerID/
--/PS1/
--/PS2/
--/GameCube/
--/Dreamcast/
--/N64/


The server returns the correct memory‑card image when a player taps in, and receives updated images after gameplay.

---

## **Supported Systems**

SaveVault supports any console that uses removable memory cards, including:

- PlayStation (PS1)  
- PlayStation 2  
- Nintendo GameCube  
- Sega Dreamcast  
- Nintendo 64 (via Controller Pak‑style adapter)

Systems without memory cards (NES, SNES, Genesis) are out of scope.

---

## **Features**

- **Tap‑to‑Play:** RFID/NFC token selects the correct save automatically  
- **Authentic Hardware:** No console mods or BIOS patches  
- **Local‑First Sync:** Writes cached locally, synced after completion  
- **Version History:** Server can maintain per‑player save versions  
- **Multiplayer Ready:** Two adapters → two memory‑card slots  
- **Secure Transport:** TLS 1.2/1.3 for adapter ↔ server communication  

---

## **Hardware Status**

SaveVault currently exists as:

- a validated electrical prototype (Arduino‑based jig)  
- a complete reproducible hardware design  
- a 3D‑printable enclosure concept  
- a wiring harness and pinout model  
- a full system architecture ready for implementation  

A consolidated PCB is planned for a future revision.

---

## **Development History**

SaveVault builds on community prior art and hands‑on prototyping:

- **memcarduino** and **memcardrex** by ShendoXT provided verified PS1 memory‑card protocol behavior and block‑level access.  
- Early prototypes validated electrical signaling and timing using an Arduino Uno and a hand‑built breakout jig.  
- Hardware design refinement produced a reproducible adapter concept using modular components and a 3D‑printed shell.  
- The SaveVault architecture extended these principles into a complete system linking RFID identity, memory‑card emulation, and a local save server.

---

## **License**

SaveVault is released under the **CERN Open Hardware Licence Version 2 – Permissive (CERN‑OHL‑P)**.  
You may copy, modify, manufacture, and distribute this design, provided attribution is maintained and no patent restrictions are imposed on others.

---

## **Defensive Publication**

This repository contains a public technical disclosure intended to establish prior art.  
No party may claim exclusive patent rights over SaveVault or any substantially similar system.

---

## **Repository Structure (Future)**


---

## **Next Steps**

Future revisions may include:

- consolidated PCB design  
- firmware reference implementation  
- server configuration scripts  
- expanded console support  
- enclosure refinements  

Contributions, forks, and derivative designs are welcome under the CERN‑OHL‑P license.
