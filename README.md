# Custom STM32 & AS5600 Magnetic Encoder PCB

This project bridges software logic with physical hardware design. It features a complete schematic and 2-layer PCB layout engineered in KiCad, integrating an STM32F103C8T6 microcontroller with an AS5600 12-bit magnetic rotary position sensor.

## 3D Board Render
<img width="769" height="539" alt="pcb_3D1" src="https://github.com/user-attachments/assets/4a60fb45-8ad5-4b43-8115-3bb2fa0df8ed" />
<img width="898" height="534" alt="pcb_3D2" src="https://github.com/user-attachments/assets/48b6b10b-cadd-4e05-a813-9cd61984efc0" />


## System Architecture & Schematics & PCB Layout
<img width="851" height="631" alt="Pcb_2D" src="https://github.com/user-attachments/assets/35b628dc-1f6c-4803-b9c5-6103ce5f7033" />
<img width="1253" height="838" alt="Pcb_schematic" src="https://github.com/user-attachments/assets/8f59995c-fb48-4eaf-a7a8-dcbac377a935" />


## Core Hardware Engineering Features

This board was designed with proper embedded hardware fundamentals to ensure stable, noise-free operation:

### 1. Power Delivery & Regulation
* **USB-C Integration:** Designed with a USB-C receptacle featuring proper 5.1kΩ pull-down resistors on the CC1/CC2 lines to successfully negotiate 5V power from standard Type-C host devices.
* **Linear Regulation:** Utilizes an AMS1117-3.3V Low-Dropout (LDO) regulator with dedicated 10µF input/output smoothing capacitors to provide a stable 3.3V rail for the MCU and sensor.

### 2. Signal Integrity
* **I2C Protocol:** Hardware-level I2C implementation featuring dedicated 4.7kΩ pull-up resistors on the SDA and SCL lines for reliable communication with the AS5600 encoder.
* **MCU Decoupling:** Strategically placed 100nF decoupling capacitors parallel to the STM32 VDD/VSS pins to filter high-frequency transient noise.

### 3. Clocking & Debugging
* **External HSE:** Integrates an 8MHz external crystal oscillator with matched 22pF load capacitors for precise system timing.
* **Exposed Interfaces:** Routed dedicated headers for Serial Wire Debug (SWD) and USART, allowing for direct bare-metal flashing, debugging, and real-time serial telemetry.

## PCB Routing & Design Methodology
Instead of relying on auto-routing, the board was manually routed with strict adherence to electrical design rules and signal integrity practices.

* **Calculated Trace Widths:** Utilized the KiCad PCB Calculator to determine appropriate trace widths. Power delivery lines (5V VBUS and 3.3V rails) were widened to safely handle maximum current draw without thermal issues, while standard GPIO/Signal traces were kept to standard minimums to optimize routing space.
* **Copper Pours & Grounding:** Implemented continuous top and bottom layer ground planes (GND copper pours) with thermal reliefs. This minimizes ground loop inductance, reduces EMI, and provides a stable reference voltage for the onboard ADC and AS5600 sensor.
* **Design Rules Check (DRC):** Board successfully passes all strict manufacturing DRC and ERC (Electrical Rules Check) constraints for clearances, via drill sizes, and silkscreen overlapping, ensuring it is fully ready for physical fabrication.


## Core Hardware Engineering Features
This board was designed with proper embedded hardware fundamentals to ensure stable operation:

* **Power Negotiation:** Designed with a USB-C receptacle featuring 5.1kΩ pull-down resistors on the CC1/CC2 lines to successfully negotiate 5V power from standard Type-C chargers.
* **Linear Regulation:** Utilizes an AMS1117-3.3V Low-Dropout (LDO) regulator with dedicated 10µF input/output smoothing capacitors.
* **Signal Integrity:** Hardware-level I2C implementation featuring dedicated 4.7kΩ pull-up resistors on the SDA and SCL lines. 100nF decoupling capacitors are strategically placed parallel to the STM32 VDD/VSS pins to filter high-frequency transient noise.
* **Exposed Interfaces:** Routed dedicated headers for Serial Wire Debug (SWD) and USART, allowing for direct bare-metal flashing, debugging, and real-time serial telemetry.

## Manufacturing Files (Gerbers & BOM)
[Bill_of_Materials_Magnetic_Encoder.pdf](https://github.com/user-attachments/files/26691896/Bill_of_Materials_Magnetic_Encoder.pdf)
[Magnetic_Encoder_PCB.zip](https://github.com/user-attachments/files/26691874/Magnetic_Encoder_PCB.zip)


