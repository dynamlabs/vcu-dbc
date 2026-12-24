# Dynam Labs DBC Files

DBC files for interfacing with Dynam Labs VCU+ (Vehicle Control Unit).

| Firmware | File |
|----------|------|
| 3.0.1 and newer | [`dynam-VCU+.dbc`](dynam-VCU+.dbc) |
| 3.0.0 | [`legacy/firmware-3.0.0/dynam-VCU+.dbc`](legacy/firmware-3.0.0/dynam-VCU+.dbc) |
| 2.x | [`legacy/firmware-2.x/dynam-VCU+.dbc`](legacy/firmware-2.x/dynam-VCU+.dbc) |

The RealDash files in `legacy/firmware-2.x` are for firmware 2.x only.

## Pulse: the official dash and diagnostics app

[Pulse](https://dynamlabs.com/pulse) is our instrument cluster and CAN diagnostics app for VCU+. It already knows these messages, so you don't need to load a DBC. You get a live cluster, fault codes, cell voltages and a drive log.

It runs on iOS, Android and embedded Linux, and connects through a CAN adapter. [Try the web demo](https://dynamlabs.com/pulse).

Use the DBC files here to connect your own dash, logger or controller.

## Setup

In Bolt, enable CAN Broadcast and choose its bus (CAN2 or CAN3). The VCU accepts commands on CAN2 and CAN3. Gear requests need the CAN shifter type, and torque requests need the CAN pedal type.

The VCU ignores torque requests until the sender authenticates. Contact Dynam Labs for access.

## Messages from the VCU

| ID | Name | Length (bytes) | Cycle (ms) | Description |
|----|------|----------------|------------|-------------|
| 0x063 | VCU_authStatus | 8 | - | Throttle authentication status |
| 0x066 | VCU_state | 8 | 50 | Gear, vehicle state, pedal, brake, ignition, speed |
| 0x068 | VCU_bootTime | 8 | 1000 | Uptime and DBC schema version |
| 0x069 | VCU_powerFlow | 8 | 50 | Pack, motor and regen power |
| 0x06B | VCU_limits | 8 | 50 | Torque, power and regen limits, limp reason |
| 0x06C | VCU_rangeEst | 8 | 1000 | Range estimate and consumption |
| 0x06D | VCU_busHealth | 8 | 200 | Health of each CAN bus |
| 0x06E | VCU_version | 8 | 1000 | Firmware and loader version |
| 0x06F | VCU_gitHash | 8 | 1000 | Firmware and loader git hash |
| 0x084 | VCU_errorStatus | 8 | 500 and on change | Number of active errors and the primary one |
| 0x085 | VCU_errorList | 8 | 500 and on change | List of active error codes |
| 0x087 | VCU_errorMeta | 8 | 500 and on change | Details of each active error |
| 0x0C8 | DIP_state | 8 | 10 | Primary inverter speed, torque, voltage, current |
| 0x0C9 | DIS_state | 8 | 10 | Secondary inverter speed, torque, voltage, current |
| 0x0CA | DIP_temperature | 4 | 100 | Primary inverter temperatures |
| 0x0CB | DIS_temperature | 4 | 100 | Secondary inverter temperatures |
| 0x120 | CHG_state | 8 | 200 | Charger state |
| 0x12C | BMS_info | 6 | 100 | Pack voltage, lowest and highest cell voltage |
| 0x12D | BMS_power | 8 | 100 | Pack current, state of charge, current limits |
| 0x12E | BMS_thermal | 8 | 200 | Pack temperatures |
| 0x12F | BMS_cells | 8 | 500 | Cell count, lowest and highest cell, balancing |
| 0x130 | BMS_prechargeProgress | 4 | 50 | Precharge state and contactors |
| 0x131 | BMS_isolation | 4 | 500 | Isolation resistance |
| 0x132 | BMS_diagnosticBlob | 8 | 500 | Individual cell voltages and resistances |
| 0x180 | ENV_ambient | 4 | 1000 | Ambient and cabin temperature |
| 0x191 | GPS_fix | 8 | 1000 | GPS fix, satellites, altitude, time |
| 0x192 | VCU_gps | 8 | 10 | GPS position, speed and heading |
| 0x1A0 | LV_status | 4 | 500 | 12 V battery |
| 0x1A1 | DCDC_status | 5 | 500 | DC-DC converter |
| 0x210 | VCU_ain12 | 4 | 1000 | Analog inputs 1-2 |
| 0x211 | VCU_ain34 | 4 | 1000 | Analog inputs 3-4 |
| 0x220 | VCU_tempAux | 8 | 1000 | Auxiliary temperatures 1-4 |
| 0x221 | VCU_ain56 | 4 | 1000 | Analog inputs 5-6 |
| 0x222 | VCU_ain78 | 4 | 1000 | Analog inputs 7-8 |
| 0x223 | VCU_dinStatus | 4 | on change | Digital inputs |
| 0x224 | VCU_outStatus | 4 | on change | Outputs |
| 0x230 | VCU_canKeypad | 2 | on change | CAN keypad buttons |

## Commands to the VCU

| ID | Name | Length (bytes) | Cycle (ms) | Description |
|----|------|----------------|------------|-------------|
| 0x062 | VCU_authRequest | 8 | - | Throttle authentication request |
| 0x064 | VCU_torque | 4 | 10 | Torque request (CAN pedal) |
| 0x065 | VCU_shift | 4 | 50 | Gear, drive mode and regen level request |

If you set the pedal **output** to CAN, the VCU itself sends `0x064` on CAN2. Don't send your own torque requests on that bus then.

### Alive counter and CRC

`0x064` and `0x065` carry both, in bytes 2 and 3:

- **Counter:** add 1 to the 4-bit counter for every frame (0-15, then 0 again), separately for each message. The VCU drops a frame that repeats the last counter.
- **CRC:** CRC-8 SAE J1850 (polynomial `0x1D`, initial value `0xFF`, final XOR `0xFF`) over the CAN ID as 4 bytes, little endian, followed by bytes 0-2 of the frame.

For example, `0x065` with gear Drive, no drive mode change, regen level unchanged (15) and counter 0 is `04 0F 00 2A`.

To change only the gear, send `MCU_regenLevel` 15 so the regen level stays as it is.

## Values that need care

- **Pack temperatures** (`BMS_thermal`): 215 °C means no data. The coolant and in-pack ambient temperatures always send it.
- **Ambient and cabin temperature** (`ENV_ambient`): -1337 °C means the sensor is missing or invalid.
- **Always 0 for now:** `BMS_soh`, `LV_battI`, `CHG_remainingMin` and `VCU_busTxErrorCount`.
- **AC charging:** `CHG_acVoltage` is assumed (120 or 240 V), and `CHG_acCurrent` is the limit from the EVSE. Neither is measured.
- **Cell numbers:** `BMS_cellMinIdx` and `BMS_cellMaxIdx` count from 0, but the cell signals in `BMS_diagnosticBlob` start at 1. Index 0 is `BMS_cell1V`.
- **Cell balancing:** `BMS_balancingMask` holds the cell voltage spread in mV, not a mask.

## Schema version

The VCU sends the version of its CAN schema in `VCU_bootTime` (`0x068`). It is separate from the firmware version: firmware 3.0.1 uses schema 2.1.0, and firmware 3.0.0 uses 2.0.0. Use it to pick the right DBC file.

## Resources

For more information about Dynam Labs VCU, visit [dynamlabs.com/vcu](https://dynamlabs.com/vcu).
