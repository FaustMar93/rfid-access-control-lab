# 13.56 MHz RFID & Door-Control Prototype Lab

**Status:** In Progress — Planned (Scheduled Following Low-Voltage Diagnostics Lab)  
**Focus:** 13.56 MHz RFID badge authentication, low-voltage relay switching, door contact sensors, and physical access control troubleshooting.

## Objective
Prototype a scaled-down commercial door access circuit to test 13.56 MHz RFID tag reads, verify Normally Closed (NC) vs. Normally Open (NO) sensor logic, and document Fail-Safe vs. Fail-Secure lock behavior.

---

## Lab Checklist

### Phase 1: Architecture & Pinout Planning *(Active Now)*
- [x] Define target frequency (13.56 MHz) and core circuit components
- [ ] Document Arduino-to-RC522 SPI pinout and relay wiring schematic

### Phase 2: 13.56 MHz RFID Integration *(Pending Hardware)*
- [ ] Wire RC522 13.56 MHz RFID reader module and verify tag UID detection
- [ ] Configure authorized vs. unauthorized badge access logic with visual/serial logging

### Phase 3: Relay & Door Contact Testing *(Pending Hardware)*
- [ ] Connect a 5V relay module to simulate access-controlled lock release
- [ ] Wire a magnetic reed door contact switch and test Normally Closed (NC) vs. Normally Open (NO) states
- [ ] Demonstrate and document Fail-Safe (maglock) vs. Fail-Secure (electric strike) wiring behavior

### Phase 4: Fault Simulation & Verification *(Pending Hardware)*
- [ ] Test common field faults (power loss, open sensor loop, RF interference near metal)
- [ ] Verify circuit voltages and continuity using a digital multimeter and publish test log

---

## Planned Components
| Component | Purpose |
| :--- | :--- |
| **Arduino Uno (or compatible board)** | Access control logic controller |
| **RC522 13.56 MHz RFID Module + Keycards** | Proximity badge reading and authentication |
| **5V Relay Module** | Low-voltage lock switching simulation |
| **Magnetic Door Contact (Reed Switch)** | Door open/closed status monitoring (NC/NO) |
| **Breadboard, Jumper Wires, LEDs** | Circuit prototyping and lock-state indicators |

---

## Planned Folder Structure
- **`diagrams/`** — SPI wiring map and Fail-Safe vs. Fail-Secure relay diagrams
- **`code/`** — Arduino sketch for RFID UID validation and relay/sensor state logging
- **`logs/`** — Troubleshooting notes and fault-simulation test results
- **`photos/`** — Wiring build photos and active circuit test captures

*Repository is actively updated as hardware arrives and testing progresses.*

