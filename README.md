# 13.56 MHz RFID & Door-Control Prototype Lab

**Status:** Phase 1 Complete (Architecture & Pinouts) | Phases 2–4 Pending Hardware (Scheduled Following Low-Voltage Diagnostics Lab)  
**Focus:** 13.56 MHz RFID badge authentication, low-voltage relay switching, door contact sensors, and physical access control troubleshooting.

## Objective

Prototype a scaled-down commercial door access circuit to test 13.56 MHz RFID tag reads, verify Normally Closed (`NC`) vs. Normally Open (`NO`) sensor logic, document Fail-Safe vs. Fail-Secure lock behavior, and contrast bench prototyping against hardened enterprise access control deployments.

---

## Phase 1 Deliverable: Architecture, Pinout & Lock Logic

### Arduino Uno ↔ RC522 (13.56 MHz) SPI Pinout

> **Hardware Safety Note:** The `MFRC522` module is strictly **`3.3V`**. Connecting `VCC` to the Arduino `5V` rail will permanently damage the RFID reader.

| RC522 Pin | Arduino Uno Pin | Signal Function |
| :--- | :--- | :--- |
| `3.3V` | `3.3V` | Regulated power input (**do not use `5V`**) |
| `GND` | `GND` | Common ground reference |
| `RST` | `D9` | Reset control |
| `SDA (SS)` | `D10` | SPI Slave Select |
| `MOSI` | `D11` | SPI Master Out / Slave In |
| `MISO` | `D12` | SPI Master In / Slave Out |
| `SCK` | `D13` | SPI Serial Clock |
| `IRQ` | *Not Connected* | Optional interrupt pin |

### 5V Relay Module — Fail-Safe vs. Fail-Secure Wiring Logic

| Lock Type | Relay Terminals | Resting State (Locked) | Authorized Badge Tap | Power Loss Behavior |
| :--- | :--- | :--- | :--- | :--- |
| **Fail-Safe (Maglock)** | `COM` + `NC` | Circuit closed (powered/held) | Relay opens circuit for 5s (unlocks) | **Unlocks** for life-safety egress |
| **Fail-Secure (Electric Strike)** | `COM` + `NO` | Circuit open (unpowered/latched) | Relay closes circuit for 5s (unlocks) | **Remains locked** mechanically |

---

## Enterprise Physical Security Context

Bench prototyping verifies core authentication and relay mechanics, while production commercial installations add layered defenses against badge cloning and bus tampering:

| Security Layer | Bench Prototype (This Lab) | Commercial Enterprise Standard | Risk Mitigated |
| :--- | :--- | :--- | :--- |
| **Credential Security** | Static UID read (`MIFARE Classic` / 4-byte or 7-byte UID) | Mutual encryption (`MIFARE DESFire EV2/EV3`, `HID Seos`) | Prevents unauthorized badge cloning |
| **Reader-to-Panel Bus** | Local SPI jumper wiring (analogous to legacy 26-bit Wiegand) | **OSDP v2** over RS-485 with `AES-128` Secure Channel | Blocks wire sniffing, replay attacks, and undetected reader disconnects |
| **Life-Safety Power** | 5V bench relay switching test LEDs / low-current load | Dedicated `12V / 24V DC` PSU routed through `FACP` fire-drop & `REX` egress chain | Guarantees fail-safe fire release and prevents panel brownouts |

*For point-to-point commercial 12V DC fail-safe maglock schematics, FACP fire-drop wiring, and multimeter bench diagnostics, see my companion repo: [low-voltage-diagnostics-cabling-lab](https://github.com/FaustMar93/low-voltage-diagnostics-cabling-lab).*

---

## Lab Checklist

### Phase 1: Architecture & Pinout Planning (Complete)
- [x] Define target frequency (`13.56 MHz`) and core circuit components
- [x] Document Arduino-to-RC522 SPI pinout, `3.3V` power constraint, and Fail-Safe vs. Fail-Secure relay logic
- [x] Map bench prototype architecture against commercial enterprise standards (`DESFire` / `OSDP v2`)

### Phase 2: 13.56 MHz RFID Integration (Pending Hardware)
- [ ] Wire `RC522` 13.56 MHz RFID reader module and verify tag UID detection via Serial Monitor
- [ ] Configure authorized vs. unauthorized badge access logic with LED/serial event logging

### Phase 3: Relay & Door Contact Testing (Pending Hardware)
- [ ] Connect a 5V relay module to simulate timed access-controlled lock release
- [ ] Wire `MC-38` magnetic reed door contact switch and test `NC` vs. `NO` supervision states
- [ ] Demonstrate and document Fail-Safe (maglock) vs. Fail-Secure (electric strike) wiring behavior

### Phase 4: Fault Simulation & Verification (Pending Hardware)
- [ ] Test common field faults (power loss, open sensor loop, RF detuning/interference near metal surfaces)
- [ ] Verify circuit voltages and continuity using an `AstroAI DM6000AR` digital multimeter and publish test log

---

## Planned Components

| Component | Purpose | Status |
| :--- | :--- | :--- |
| **Arduino Uno** (or compatible board) | Access control logic controller | Pending |
| **RC522 13.56 MHz RFID Module + Keycards** | Proximity badge reading and UID authentication | Pending |
| **5V Single-Channel Relay Module** | Low-voltage lock switching simulation (`COM`/`NO`/`NC`) | Pending |
| **MC-38 Magnetic Door Contact (Reed Switch)** | Door open/closed supervision (`NC`) | On Hand |
| **AstroAI DM6000AR Digital Multimeter** | Circuit voltage and continuity verification | On Hand |
| **Breadboard, Jumper Wires, Red/Green LEDs, 220Ω Resistors** | Circuit prototyping and access granted/denied indicators | Pending |

---

## Planned Folder Structure

* `diagrams/` — SPI wiring map and Fail-Safe vs. Fail-Secure relay diagrams
* `code/` — Arduino sketch for RFID UID validation and relay/sensor state logging
* `logs/` — Troubleshooting notes, Serial Monitor captures, and fault-simulation test results
* `photos/` — Wiring build photos and active circuit test captures

*Repository is actively updated as hardware arrives and testing progresses.*
