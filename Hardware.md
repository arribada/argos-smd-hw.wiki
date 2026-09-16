# Technical Specifications

**Dimensions:** 20x20x2 mm, <1 gram

**Power Supply Voltages:**
* Core Supply (VDD): 1.8V to 3.6V, typical 3.3V
* Backup Supply (VBAT): 1.55V to 3.6V (RTC/backup domain only, not useful with the default firmware: tie it to VDD)
* External Power Amplifier (VDD_EXTPA): 3.3V nominal (required to reach the specified RF output power)
**LPM wake-up pin with the default firmware: PB3 (module pad P23, WKUP3).**
- Active HIGH: drive PB3 HIGH to wake the module from STANDBY or SHUTDOWN, keep it LOW otherwise.
    - PB3 is shared with **SWO**. Do not use the optional SWO trace on designs that rely on the wake-up pin, and do not leave PB3 floating (the internal pull is disabled while WKUP3 is armed, which can cause false wake-ups).- **LPM (Low Power Mode) with the default firmware is set to PB13.**
    - PB13 (pad P0) is a free GPIO and is **not** used for wake-up.
**Power Consumption:** 
* TX Power: 26 dBm (~400 mW) @ 250mA
* Low power modes (measured, SMD_PA board, UART): None 5.5 mA, Sleep 2.5 mA, STOP 1.38 mA, Standby ~0.93 µA, Shutdown ~0.93 µA (see [Low Power Modes](https://github.com/arribada/argos-smd-at-kineis-firmware/wiki/8-%E2%80%90-Low-Power-Modes))

**Argos Modulation (uplink):** LDA2, LDK, VLD4A

# Block diagram

The following block diagram illustrates the main components of the Argos-SMD and provides a brief description of the components used in the Wings-SMD. The Wings-SMD serves as a good example of the minimal requirements for integrating the Argos-SMD into an existing device. This Wings-SMD is designed to work with a Feather board, which supplies the main 3.3V power for the SMD and the VBAT or VUSB supply for the PA.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c14b3b71-39f4-4763-b692-62cc23cd8d61" alt="Block Diagram">
</p>
Find below the STM32WL55JC and the GR5504 block diagrams (extracted from datasheet).
<table align="center">
  <tr>
    <td><img src="https://github.com/user-attachments/assets/014e656c-54d5-4446-a7c1-9bafcd9d6a7b" alt="STM32WL55JC Block Diagram"></td>
    <td><img src="https://github.com/user-attachments/assets/75d6b2b9-7cdd-4d76-bda8-b366477fb6ed" alt="GR5504 Block Diagram"></td>
  </tr>
</table>

# Power requirements

The Argos-SMD module requires two separate power supplies. 
* One power source is dedicated to the main component, the [STM32WL55JC](https://www.st.com/en/microcontrollers-microprocessors/stm32wl55jc.html). 
  * 1.8 V to 3.6 V power supply
  * – 40 °C to +105 °C temperature range
  * Shutdown mode: 31 nA (V DD = 3 V)
  * Standby (+ RTC) mode:
    * 360 nA (VDD = 3 V)
    * Stop2 (+ RTC) mode: 1.07 μA (V DD = 3 V)
    * Active-mode MCU: < 72 μA/MHz (CoreMark ®)
    * Active-mode RX: 4.82 mA
    * Active-mode TX: 15 mA at 10 dBm and 87 mA at 20 dBm (LoRa ® 125 kHz)
* A second 3.3V power supply is needed for the RF signal power amplifier, the [GR5504](https://www.guerrilla-rf.com/products/detail/sku/GRF5504). The RF amplifier should be powered by a buck-boost regulator, such as the TPS63901, which features low quiescent current and delivers 400 mA at 3.3V. 

Without these dedicated power supplies, the Argos-SMD module cannot function as a standalone or co-processor unit.


# Pinout

The following image shows the pinout of the Argos-SMD.

<p align="center">
<img width="1254" height="1418" alt="smd_pin_out" src="https://github.com/user-attachments/assets/551a37cc-735e-415b-8ab5-e3c0b7df9d68" />

</p>

- The **NRST** pin already includes a pull-up resistor and an ESD protection.
- **Debugger interface pins required:**
    - **SWCLK**
    - **SWDIO**
    - **NRST**
    - **SWO** (optional, debug trace)
    - **VDD**
    - **GND**
- **UART default interface with the default Kineis firmware for AT commands:**
    - **PA2** – LPUART_TX
    - **PA3** – LPUART_RX
- **LPM wake-up pin with the default firmware: PB3 (module pad P23, WKUP3).**
    - Level signal: a rising edge wakes the module from STANDBY or SHUTDOWN, and while PB3 is HIGH the module stays awake. Keep it LOW when the module may sleep.
    - PB3 is shared with **SWO**. Do not use the optional SWO trace on designs that rely on the wake-up pin, and do not leave PB3 floating (the internal pull is disabled while WKUP3 is armed, which can cause false wake-ups).
    - PB13 (pad P0) is a free GPIO and is **not** used for wake-up.
- **SPI interface (firmware built with `COMM=SPI`):** SCK PA1 (P3), MISO PB4 (P2), MOSI PB5 (P22), NSS PA15 (P24).
- I2C, SPI, UART and free GPIO available.


# Integration

Integrating the Argos-SMD module into your design requires attention to several key hardware components and considerations. Please ensure that your system meets the following requirements for seamless operation:

* NRST Command:
  * The module’s NRST pin (with its built-in pull-up resistor and ESD protection) must be properly interfaced with a compatible programmer. This is essential for reliable firmware flashing and debugging.
* Programmer:
  * A compatible programmer is required to load firmware onto the STM32WL55JC microcontroller. Verify that your programmer supports the necessary interfaces for this module. J-Link programmer with TC2030 is used on Wings-SMD.
* Regulator for PA (TPS63901):
  * For a pre-certified device, the power amplifier (GR5504) must be powered through VDD_EXTPA (pads P7, P8) by a dedicated 3.3V supply provided by a TPS63901 buck-boost converter. It features a low quiescent current and delivers up to 400 mA at 3.3V, which is essential for the expected RF output power and for keeping the pre-certification.
  * Warning: if an alternative regulator is used, the device will not retain its pre-certified status, and the full certification process must be repeated.
* GPIO for Wake-Up:
  * If your application requires power management, connect a host GPIO to **PB3 (pad P23)**. With the default firmware, PB3 is the STM32WL55 WKUP3 pin: a rising edge wakes the module from STANDBY or SHUTDOWN, no command is needed, and the module stays awake while PB3 is HIGH. Hold it LOW (driven or with an external 10 kΩ pull-down) when the module may sleep. See the firmware [Wake-up sequence](https://github.com/arribada/argos-smd-at-kineis-firmware/wiki/8-%E2%80%90-Low-Power-Modes#wake-up-sequence-host-side) for the full procedure and timing.
* PI Filter on the Antenna:
  * The antenna output is pad P18 (50 Ω). To maximize RF performance and reduce noise, a PI filter (matching network) should be incorporated on the antenna line, close to the pad. This filter is crucial for maintaining high-quality satellite uplink communication. The u.FL connector is only present on the Wings-SMD board.

By addressing these integration requirements, you can ensure that the Argos-SMD module functions reliably—whether as a standalone unit or as a co-processor—while maintaining its pre-certified performance and efficiency.

In order to enable satellite communication, users must request a unique 32-bit ID, address, and secret key that will be uploaded to the device’s flash memory. These credentials are necessary for authentic satellite uplink operations. For new Argos users, please refer to the [aros-system.org](https://www.aros-system.org/) page for detailed instructions on how to request your credentials. For existing clients with an account, a 32-bit ID will be added to your account upon request.

By default, the device is configured with a test ID (0x11223344), which is only suitable for use with the Satellite Emulator (Emulsat – ADALM PLUTO SDR) and cannot be used for actual satellite transmissions. For operational satellite communications, you must obtain the dedicated credentials from CLS and send the appropriate AT command to the module.

Default values used with the Wings flasher for testing are:

    ID: 123456
    Address: 0x11223344
    Secret Key: 00112233445566778899AABBCCDDEEFF
