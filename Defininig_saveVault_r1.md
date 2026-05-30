# SaveVault: RFID‑Based Persistent Save‑State System for Arcade Cabinets  
**Defensive Publication Draft — v1.0 (May-29-2026)**  
**Author:** Justin Fletchall (Chandler, AZ)  
**Status:** Public, Non‑Proprietary Technical Disclosure  
**License:** CERN Open Hardware Licence Version 2 – Permissive (CERN‑OHL‑P)

---

## Abstract
SaveVault is a hardware‑software system enabling persistent, player‑specific save‑state continuity across multiple arcade visits using RFID/NFC identity tokens. The system integrates a cabinet‑mounted or console-mounted adapter that emulates original memory‑card hardware, a local server storing per‑player save images, and an RFID identity layer that automatically loads and syncs save data. SaveVault provides cross‑session continuity for retro consoles without modifying the original hardware. This disclosure describes the architecture, workflow, data structures, and implementation variations sufficient for replication. This system is being published for public use and may not be patented by any party. 


---

## 1. Purpose and Problem Statement
Arcade players often return to games that require memory cards or passwords to retain progress. Traditional arcades cannot practically manage individual memory cards, and players rarely carry their own. SaveVault solves this by providing:

- persistent save data tied to a player’s RFID bracelet  
- automatic loading and syncing of save‑state images  
- compatibility with unmodified retro consoles  
- a seamless, tap‑to‑play experience  

The system preserves the authenticity of original hardware while adding modern convenience.

---

## 2. System Architecture Overview

### A. SaveVault Adapter (Per Console)
A custom memory‑card‑shaped device that electrically emulates the original console’s memory card.

- Microcontroller (ESP32, RP2040, or equivalent)  
- Local flash buffer for temporary storage  
- Wi‑Fi or Ethernet module  
- Firmware that mimics the timing and protocol of original memory cards  
- LED status indicator  
- RFID handshake receiver (wired or wireless)  

The console believes it is communicating with a standard memory card.  
The adapter handles translation, buffering, and network sync.

---

### B. SaveVault Server (Local Arcade Server)
A small NAS‑style server storing all player save data.

Directory structure:

```
/saves/
   /playerID/
      /PS1/
      /PS2/
      /GameCube/
      /Dreamcast/
      /N64/
```

Each folder contains:

- memory card images  
- metadata  
- timestamps  
- optional version history  

Local hosting ensures speed, privacy, and reliability.

---

### C. RFID Identity Layer
Each player’s bracelet contains a unique RFID/NFC ID.

Workflow:

1. Player taps bracelet at console.  
2. Adapter receives the ID.  
3. Adapter requests the correct save image from the server, with a header to indicate which console or cabinet folder should be provided.  
4. Server returns the memory‑card image.  
5. Adapter loads it into local flash.  
6. Console boots and reads the “memory card” normally.

The tap is the selection mechanism.  
No menus required.


### D. Overview Diagram

+-------------------+         +------------------------+         +----------------------+
|       Player      |         |   SaveVault Adapter    |         |   SaveVault Server   |
|  (RFID bracelet)  |         | (per console/cabinet)  |         |   (local to arcade)  |
+---------+---------+         +-----------+------------+         +----------+-----------+
          |                               |                                 |
          | 1. Tap RFID/NFC               |                                 |
          +------------------------------>+                                 |
          |                               | 2. Request save image           |
          |                               +-------------------------------->+
          |                               |   (playerID + console type)     |
          |                               |                                 |
          |                               | 3. Return memory-card image     |
          |                               +<--------------------------------+
          |                               |                                 |
          |                               | 4. Load image into local flash  |
          |                               | 5. Emulate memory card to       |
          |                               |    console                      |
          |                               |                                 |
+---------v---------+                     |                                 |
|     Console       |<--------------------+                                 |
|(PS1/PS2/GC/DC/N64)|   6. Normal reads/writes to "memory card"             |
+-------------------+                                                       |
                                                                            |
                                                                            |

---

## 3. Read/Write Workflow

### Loading a Save
- Player taps bracelet.  
- Adapter loads the player’s save image.  
- Console boots normally.  
- Game reads from the emulated memory card.

### Saving Progress
- Game writes to the memory card.  
- Adapter stores the write locally.  
- After the write completes, adapter syncs to the server.  
- Server updates the player’s save image.

### Switching Players
- New player taps.  
- Adapter swaps memory‑card images instantly. Any pending syncs are saved in the buffer. 
- Console sees a new card.

### Multiplayer
- Two adapters → two memory‑card slots.  
- Each tied to a different bracelet tap.

---

## 4. Supported Systems
SaveVault supports any console that uses removable memory cards, including:

- PlayStation (PS1)  
- PlayStation 2  
- GameCube  
- Dreamcast  
- Nintendo 64 (via Smart Pak‑style adapter)

Systems without memory cards (NES, SNES, Genesis) bypass SaveVault entirely.

---

## 5. Reliability and Safety Considerations

- Local buffering prevents data loss during gameplay.  
- Sync occurs only after successful writes.  
- Server maintains version history for rollback.  
- Adapters include watchdog timers to prevent lockups.  
- Consoles remain unmodified, preserving authenticity.  

---

## 6. Data Flow Diagram (Text Description)

### A. Read Path
[Player taps bracelet]
        |
        v
+------------------------+
|  RFID Reader / Antenna |
+-----------+------------+
            |
            v
+------------------------+
|   SaveVault Adapter    |
| - Reads RFID ID        |
| - Identifies console   |
+-----------+------------+
            |
            | Request (playerID, consoleType)
            v
+------------------------+
|   SaveVault Server     |
| - Looks up /saves/     |
|   /playerID/console/   |
+-----------+------------+
            |
            | Memory-card image
            v
+------------------------+
|   SaveVault Adapter    |
| - Stores image in      |
|   local flash          |
| - Presents as memory   |
|   card to console      |
+-----------+------------+
            |
            v
+------------------------+
|       Console          |
| - Boots game           |
| - Reads save data      |
+------------------------+


### B. Write Path
+------------------------+
|       Console          |
|  Game writes to card   |
+-----------+------------+
            |
            | Memory-card protocol (writes)
            v
+------------------------+
|   SaveVault Adapter    |
| - Captures writes      |
| - Updates local image  |
+-----------+------------+
            |
            | After write completes
            | Sync (playerID, consoleType, image)
            v
+------------------------+
|   SaveVault Server     |
| - Overwrites or        |
|   versions save image  |
+------------------------+

### C. MultiPlayer
          Player A tap                      Player B tap
                |                                  |
                v                                  v
        +---------------+                  +---------------+
        | Adapter Slot1 |                  | Adapter Slot2 |
        +-------+-------+                  +-------+-------+
                |                                  |
                v                                  v
        +-----------------------------------------------+
        |                 Console                       |
        |        Memory Card Slot 1 & 2                |
        +-----------------------------------------------+

---

## 7. Save‑State Format Specification

### PlayStation 1 (PS1)
A PS1 memory card is a 131,072‑byte (128 KB) raw image containing 15 save slots.  
Each slot consists of a 128‑byte header and an 8,192‑byte data block.  
The card begins with a signature block containing the “MC” magic value.  
Slot headers include block type, save size, next‑slot pointer, region code, save name, and checksum.  
Supported container formats include RAW (.mcr/.mcd), GME, VGS, VMP, and MCX.  
RAW 128 KB images are recommended for SaveVault.  


### PlayStation 2 (PS2)
PS2 memory cards are typically 8 MB and stored as monolithic `.ps2` images.  
These contain a Sony filesystem and thousands of blocks.  
Folder‑based cards exist but are not BIOS‑compatible and should not be used for SaveVault.  
Use standard 8 MB `.ps2` images.  


### GameCube
GameCube saves use the GCI format for individual saves or full‑card raw images.  
GCI files contain metadata, banner/icon data, and game‑specific payloads.  
Use raw card images or GCI containers depending on implementation needs.

### Dreamcast (VMU)
Dreamcast uses VMI (metadata) + VMS (save data) file pairs.  
VMS files contain header, icon palette, icon frames, and save payload.  
Store VMI/VMS pairs per player.

### Nintendo 64 (Controller Pak)
N64 Controller Pak saves use EEPROM, SRAM, or FlashRAM dumps depending on the game.  
Sizes vary by title.  
Use raw dumps stored in a virtual Controller Pak per player.


---

## 8. RFID/NFC Token Behavior

### This can be customized for cost or visual presentation desires by implementing business or entity

Typical values:

- 13.56 MHz NFC  
- 4–10 cm read range  
- 4–8 byte unique ID  

Tokens act solely as identity keys, not storage devices.

---

## 9. Cabinet Module Architecture


Suggested inclusions:

- 3D‑printed or machined shell  
- Internal wiring harness  
- Power drawn from console accessory port or external supply, older consoles are unlikely to provide adequate power or USB ports so a small battery unit is likely needed for anything earlier than a PS2.   
- LED indicators for:  
  - idle  
  - reading  
  - writing  
  - syncing 
  - battery status 

### Power Considerations

- The SaveVault adapter is designed to operate comfortably within the power budget of a standard 5 V USB source. A typical configuration—consisting of an RP2040‑class microcontroller, an SD‑card interface, an RFID/NFC reader, and several low‑current status LEDs—draws approximately 180–250 mA during normal operation, with short peaks up to ~300 mA during SD‑card activity. This makes the system fully compatible with the 5 V USB ports found on most modern displays and televisions, which typically supply 500 mA (USB 2.0) or 900 mA (USB 3.x).

- USB power is the preferred method for SaveVault installations due to its reliability, simplicity, and universal availability on modern displays.

- For legacy displays or cabinets without USB power, a battery‑backed solution MAY be used. A typical daily power budget of ~200 mA for 8 hours (≈ 1.6 Ah at 5 V, roughly 8 Wh) is sufficient for a full operating day. A single 18650 Li‑ion cell with a boost converter can provide approximately one day of runtime; a dual‑cell pack offers additional margin and reduced charge cycling.

---

## 10. Local‑First Storage Model
SaveVault prioritizes local storage to avoid network dependency.

- All writes are cached locally.  
- Sync occurs after write completion.  
- If the server is offline, the adapter queues sync operations.  
- Once the server returns, queued writes are committed.

This ensures no save data is lost.

---

## 11. Optional Cloud Sync Model

If included:

- Server periodically mirrors save images to cloud storage.  
- Cloud is never required for gameplay. 
- Cloud is used only for backup or cross‑location continuity.

---

## 12. Security Considerations

### Transport Layer Security (TLS)

SaveVault uses TLS to secure communication between the adapter and the local server. TLS provides three guarantees: (1) encryption of save‑state data in transit, (2) authentication of the server to prevent spoofing, and (3) integrity protection to ensure that transmitted data is not modified.

Adapters SHOULD use TLS 1.2 or TLS 1.3. A self‑signed certificate is sufficient for a local arcade environment, and adapters MAY implement certificate pinning to ensure they only communicate with the legitimate SaveVault server. Mutual TLS (mTLS) MAY be used to authenticate adapters to the server if additional device‑level security is desired.

TLS does not encrypt data at rest on the server and does not replace RFID‑based player authentication, but it provides a strong, lightweight security layer appropriate for SaveVault’s architecture.

### TLS and Transmission Reliability

TLS provides encryption, authentication, and integrity protection for all adapter ↔ server communication. TLS ensures that data cannot be read or modified in transit, and that any corrupted or tampered packets are rejected.

TLS does not handle packet loss or retransmission; these functions are provided by the underlying TCP transport and the Wi‑Fi network stack. When used together (TLS over TCP), the system guarantees that all save‑state data is delivered reliably, in order, and without modification.


---

## 13. Implementation Variations


Examples:

- Bluetooth‑based identity instead of RFID  
- QR‑code identity tokens  
- USB‑based adapters instead of memory‑card emulation  
- Cloud‑only storage  
- Local‑only storage  
- Multi‑console unified adapter  



---

## 14. Development History (Optional but Useful)
The SaveVault system evolved from a series of practical experiments and community‑supported tools that demonstrated the feasibility of memory‑card emulation on consumer microcontrollers.

- ShendoXT’s open‑source work on memcarduino and memcardrex established a reliable software pipeline for interfacing PlayStation 1 memory cards with Arduino‑class hardware and reading/writing save blocks from a host computer. These tools provided verified protocol behavior, timing characteristics, and reference implementations for block‑level access.

        https://github.com/ShendoXT/memcarduino

        https://github.com/ShendoXT/memcardrex

- Early prototyping by Justin Fletchall used an Arduino Uno connected to a PS1 memory card via a hand‑built breakout jig. This prototype validated electrical signaling, command timing, and block‑read/write behavior, demonstrating that microcontrollers could reliably emulate memory‑card transactions.

- Hardware design refinement followed, with Justin developing a reproducible hardware design that maps the memory‑card pinout to a microcontroller‑driven adapter using a 3D‑printed enclosure, a structured wiring harness, and modular components such as an SD‑card interface and RFID/NFC reader. While not yet fabricated as a consolidated PCB, the design is complete enough for replication by others.

- Concept expansion into SaveVault introduced the core innovation: linking memory‑card emulation to an RFID/NFC identity layer and a local server storing per‑player save images. This architecture enabled automatic loading and syncing of save data without modifying original consoles.

This development sequence establishes the technical lineage of SaveVault, demonstrates feasibility through working prototypes, and documents the progression from community prior art to a complete, system‑level solution.

---

## 15. License Declaration
This design is released under the **CERN Open Hardware Licence Version 2 – Permissive (CERN‑OHL‑P)**.  
Users may copy, modify, manufacture, and distribute the design, provided attribution is maintained and no patent restrictions are imposed on others.

---

## 16. Prior Art Notice
This document is published publicly to establish prior art.  
No party may claim exclusive patent rights over the SaveVault system or any substantially similar system described herein.

## 17. External Tools and Prior Art Used During Prototyping

Early prototyping of the SaveVault Adapter relied on existing open‑source tools for interfacing microcontrollers with PlayStation memory cards. These tools were used to validate electrical behavior, command timing, and block‑level read/write operations.

The following repositories by ShendoXT were instrumental:

- https://github.com/ShendoXT/memcarduino  
- https://github.com/ShendoXT/memcardrex  

These projects provided reference implementations for the PS1 memory card protocol and demonstrated that microcontrollers such as the Arduino Uno can reliably communicate with original PlayStation memory cards. This informed the feasibility of the SaveVault Adapter’s firmware design.
