# 3S LiFePO4 Battery Management System

Hardware design of a battery management system (BMS) for a 3-cell LiFePO4 pack, up to 5 A. It measures cell voltages, current and temperature, balances the cells, and can disconnect the load and the charger. Designed in KiCad 10.

> **Status: schematic complete, not built or tested.** There is no PCB layout yet. Do not connect this design to a battery without your own review and a bench test on a current-limited supply.

## Scope

**In this repository**
- Complete schematic: 14 sheets, with part numbers and footprints assigned

**Planned**
- [ ] Final footprint check
- [ ] PCB layout
- [ ] Prototype assembly and bench test
- [ ] STM32 firmware: measurement, balancing, fault handling, watchdog
- [ ] State of charge (SoC) estimation with a neural network

**Out of scope**
- Packs with more than 3 cells, or currents above 5 A
- Certified or safety-critical use, including use in a vehicle

## Specifications

| Item | Value |
|---|---|
| Battery | 3S LiFePO4, 9.6 V nominal, 10.95 V fully charged |
| Maximum current | 5 A |
| Cell monitoring | TI BQ76PL536A, 14-bit ADC, SPI |
| Current sensing | INA226 with a 10 mΩ high-side shunt, I2C |
| Balancing | Passive, 47 Ω per cell, about 78 mA at 3.65 V |
| Temperature | One 10 kΩ NTC thermistor |
| Microcontroller | STM32F407VGT6 (provisional) |
| Logic supply | AP63203 buck converter, 3.3 V |
| Interfaces | CAN, UART, SWD |

## How it works

```
              F1 (7.5 A)
Battery + ───────┬──────── Shunt ──┬── Load switch ──── Load
   │             │        (INA226) │
   │             └── 3.3 V supply  └── Charge switch ── Charger
   │
   ├── F2 (0.5 A) ── BQ76PL536A supply
   └── Cell taps ─── Filters ── BQ76PL536A ── SPI ── STM32
```

- **Load and charge switches:** each one uses two N-channel MOSFETs with joined sources, so it blocks current in both directions when off. A VOM1271 drives the gates. Both switches are off while the STM32 is in reset.
- **Separate charge switch:** the charger has its own connector, so opening the load switch alone could not stop an overcharge.
- **Monitoring after a blown fuse:** the BQ76PL536A is supplied from before F1, so it can still measure the cells if F1 blows.

## Schematic sheets

Open `BMS_SHEMATIC.kicad_pro` in KiCad 10 or newer.

| File | Content |
|---|---|
| `BMS_SHEMATIC` | Top level |
| `Battery_Pack` | Cells, connectors, fuses F1, F3 and F4 |
| `Protection_Cell1`, `Protection_Cell2`, `Protection_Circuit_Cell3` | Input filter and protection for each cell |
| `CELL1_Balencing`, `CELL2_Balenncing`, `untitled` | Balancing for cells 1, 2 and 3 |
| `Sensor_Interface` | BQ76PL536A |
| `current_sensing` | INA226 and shunt |
| `Temperature_sensing` | Thermistor network |
| `Batter_Disconnect` | Load and charge switches |
| `Power_Supp` | 3.3 V supply |
| `MCU_STM32` | STM32, crystal, CAN, UART, SWD |

## STM32 pin map

| Function | Pin | Notes |
|---|---|---|
| SPI1 SCK / MISO / MOSI | PA5 / PA6 / PA7 | BQ76PL536A, SPI mode 1 |
| Chip select | PE6 | **Inverted:** high = selected |
| CONV | PE7 | Starts a conversion |
| Data ready | PE5 | **Inverted:** low = data ready |
| FAULT / ALERT | PE3 / PE4 | From the BQ76PL536A |
| I2C1 SCL / SDA | PB6 / PB7 | INA226 |
| INA226 alert | PE2 | Active low |
| Load switch | PD12 | High = on |
| Charge switch | PD13 | High = on |
| CAN RX / TX | PB8 / PB9 | SN65HVD230 transceiver |
| UART TX / RX | PC12 / PD2 | UART5 |
| SWDIO / SWCLK | PA13 / PA14 | Programming and debug |

## Known limits

- The BQ76PL536A reports faults but does not open the switches. The firmware must turn off both when a fault is reported or communication is lost.
- F1 is the only fast short-circuit protection.
- A fully discharged pack cannot be charged through the BMS, because the charge switch needs the 3.3 V supply.
- The charger input has no reverse-polarity protection. Fit a fuse in the charger lead.

## References

- Texas Instruments, BQ76PL536A datasheet
- Texas Instruments, bq76PL536A-Q1 Reference Design (TIDUB04)
- Texas Instruments, INA226 datasheet

## Author

Raed, engineering student at ESPRIT, Tunisia.
