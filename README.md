<div align="center">
 
# README IN PROGRESS
 
# Custom Desk Fan
 
**A rechargeable desk fan built from scratch.**
 
This is a desk fan with a custom PCB, 3D printed blades and a custom case. A rotary encoder controls the speed and switches the motor on and off.
There is also a custom IR remote you can build to control the fan from across the room. You can find its GitHub repo here: [Custom IR Remote](https://github.com/StarCoder369/Custom-IR-Remote)
 
---
 
</div>
 
---
 
<details open>
<summary><h2>Table of Contents</h2></summary>
 
> The links below will not work unless that dropdown has been opened
 
- [Overview](#overview)
  - [Description](#description)
  - [Why I'm Making This](#why-im-making-this)
- [Images/Screenshots](#imagesscreenshots)
  - [Schematic](#schematic)
  - [PCB](#pcb)
  - [CAD](#cad-case)
- [BOM (Bill of Materials)](#bom)
  - [Main PCB Components](#main-pcb-components)
  - [Fan Cost](#estimated-fan-cost)
  - [Other tools/parts](#other-toolsparts)
- [About the Parts Selected](#about-parts-selected)
- [Schematic Details](#schematic-details)
- [Downloading Instructions](#downloading-instructions)
- [3D Printing Details](#details-for-3d-printing)
- [Additional Information](#additional-info)
- [Assembly](#assembly)
  - [Prepare the PCB](#1-prepare-the-pcb)
  - [Install the PCB](#2-install-the-pcb)
  - [Install the Motor, Blades and Battery](#3-install-the-motor-blades-and-battery)
  - [Install the Heat-Set Inserts](#4-install-the-heat-set-inserts)
  - [Close the Case](#5-close-the-case)
- [Flashing the Firmware](#flashing-the-firmware)
  - [Required Tools](#required-tools)
  - [Install the Arduino IDE](#1-install-the-arduino-ide)
  - [Install ESP32 Board Support](#2-install-esp32-board-support)
  - [Connect the Fan over USB](#3-connect-the-fan-over-usb)
  - [Configure the Arduino IDE](#4-configure-the-arduino-ide)
  - [Upload the Firmware](#5-upload-the-firmware)
  - [Test the Fan](#6-test-the-fan)
- [Credits](#credits)
 
</details>
 
---
 
<details open>
<summary><h2>Overview</h2></summary>
 
This is an overview of the whole project.
 
### Description
 
This is a custom desk fan that runs on a rechargeable battery. You can change the speed with a knob on the fan itself, or with an IR remote. It charges over USB-C and can keep running while it's plugged in.
 
The CAD files can be found here: [Onshape Link]()
 
### How it works
 - Press the rotary encoder to switch the motor on and off.
 - Turn the rotary encoder to change the fan speed.
 - Powered by a LiPo battery that recharges over a USB-C cable.
 - Can run while plugged in.
 - Has an IR receiver so the [Custom IR Remote](https://github.com/StarCoder369/Custom-IR-Remote) can control it.
 - Two rows of 8 LEDs show the battery level and the fan speed.
 
### Main Components
 
<details open>
<summary><strong>Main Parts</strong></summary>
 
| Component | Purpose |
|:---|:---|
| **Rotary Encoder** | Switches the motor on/off and controls the speed |
| **IR Receiver** | Lets the fan be controlled with a remote |
| **Battery** | Powers the fan and can be recharged |
| **LEDs** | Show the battery level and fan speed |
| **DC Motor** | Spins the 3D printed blades |
 
Most parts are either soldered onto the PCB or connected to it with wires.
 
</details>
 
<details open>
<summary><strong>Custom PCB</strong></summary>
 
- Handles charging, power, the motor signal, the LEDs and the inputs
- Keeps everything neat, with a lot less loose wiring
- This is what all the other parts connect to
 
</details>
 
<details open>
<summary><strong>IR Receiver</strong></summary>
 
- Receives commands from the IR remote
- Connects to the 3-pin J2 header with three wires
 
</details>
 
<details open>
<summary><strong>Microcontroller</strong></summary>
 
- An ESP32-C3 module, the brain of the fan
- Soldered onto the PCB
- Has Wi-Fi and Bluetooth, in case I want to make an app later
 
</details>
 
<details open>
<summary><strong>Motor and Driver</strong></summary>
 
- A small DC motor spins the blades
- A MOSFET driver board powers the motor, using the control signal from the PCB
 
</details>
 
<details open>
<summary><strong>Power Switch</strong></summary>
 
- Turns the whole fan on and off
- The battery can still charge while it's off
- Connected to the PCB with three wires
 
</details>
 
<details open>
<summary><strong>USB-C Port</strong></summary>
 
- Charges the battery
- Also used to upload the firmware, so no separate programmer is needed
 
</details>
 
<details open>
<summary><strong>Heat-Set Inserts</strong></summary>
 
- The case design isn't finalized yet
 
</details>
 
<details open>
<summary><strong>BOOT Button</strong></summary>
 
- A backup for uploading firmware if the computer can't do it on its own
- Not needed during normal use
 
</details>
 
### Why I'm Making This
 
I'm making this desk fan because I want to get better at hardware and electronics. I'm still a beginner as of making this project, so I wanted to build something that would help me learn and also be useful.
 
I picked a fan since the basic idea is simple, but there are a lot of parts to learn from: battery charging, power converters, LEDs, a motor, wireless and case design.
 
I also decided to make my own IR remote instead of buying one. Mine isn't as compact and doesn't have as many buttons as the generic remotes you can find online, but it's something I made, and that makes it better and more fun for me.
 
</details>
 
---
 
<details open>
<summary><h2>Images/Screenshots</h2></summary>
 
This is where I'm going to add all the images and screenshots.
 
### Schematic
 
<details>
<summary><strong>Click here to hide/show all schematic images</strong></summary>
 
#### Microcontroller Portion
 
[Microcontroller screenshot will go here later]
 
---
 
#### Charger Portion
 
[Charger screenshot will go here later]
 
---
 
#### USB-C Input Portion
 
[USB-C input screenshot will go here later]
 
---
 
#### Power Portion (3.3V and 5V)
 
[Power screenshot will go here later]
 
---
 
#### LED Portion
 
[LED screenshot will go here later]
 
---
 
</details>
 
### PCB
 
<details>
<summary><strong>Click here to hide/show all PCB images</strong></summary>
 
#### PCB (Showing Filled Zones)
 
[PCB with filled zones screenshot will go here later]
 
---
 
#### PCB (Not Showing Filled Zones)
 
[PCB without filled zones screenshot will go here later]
 
---
 
#### PCB with 3D Models
 
[PCB 3D view screenshots will go here later]
 
</details>
 
### CAD (Case)
 
<details>
<summary><strong>Click here to hide/show all CAD images</strong></summary>
 
#### Base
 
[Base CAD screenshot will go here later]
 
---
 
#### Base Lid
 
[Base lid CAD screenshot will go here later]
 
---
 
#### Stem and Motor Mount
 
[Stem and motor mount CAD screenshot will go here later]
 
---
 
#### Fan Blades
 
[Fan blade CAD screenshot will go here later]
 
---
 
#### Fan Guard
 
[Fan guard CAD screenshot will go here later]
 
---
 
#### Everything Together
 
[Full assembly CAD screenshot will go here later]
 
---
 
#### Exploded View
 
[Exploded view screenshot will go here later]
 
---
 
</details>
 
</details>
 
---
 
<details open>
<summary><h2 id="bom">BOM</h2></summary>
 
### Main PCB Components
 
#### Assembled by JLCPCB
 
| **Ref.** | **Component** | **Exact Part** | **Qty** | **Type** | **Est. Cost (each)** | **KiCad Footprint** | **Supplier/Purchase Link** | **Purpose/Notes** |
|:--------:|---------------|----------------|:-------:|:--------:|---------------:|---------------------|----------------------------|-------------------|
| U1 | Microcontroller | ESP32-C3-WROOM-02-N4 | 1 | SMD | $3.07 | `RF_Module:ESP32-C3-WROOM-02` | [C2934560](https://jlcpcb.com/partdetail/C2934560) | Runs the fan and has Wi-Fi and Bluetooth. |
| U2 | Battery Charger | TI BQ24074RGTR | 1 | SMD | $2.50 | `Package_DFN_QFN:VQFN-16-1EP_3x3mm_P0.5mm_EP1.6x1.6mm` | [C54313](https://jlcpcb.com/partdetail/TexasInstruments-BQ24074RGTR/C54313) | Charges the battery and powers the fan from USB. |
| U7 | USB ESD Protection | USBLC6-2SC6 | 1 | SMD | In assembly quote | `Package_TO_SOT_SMD:SOT-23-6` | [C7519](https://lcsc.com/product-detail/C7519.html) | Protects the USB data lines from static. |
| U8 | 3.3V Regulator | TI TPS63031DSKR | 1 | SMD | $1.04 | `Package_SON:WSON-10-1EP_2.5x2.5mm_P0.5mm_EP1.2x2mm` | [C15516](https://jlcpcb.com/partdetail/TexasInstruments-TPS63031DSKR/C15516) | Makes 3.3V for the microcontroller. |
| U9 | 5V Boost Converter | TI TPS61023DRLR | 1 | SMD | In assembly quote | `footprints:DRL0006A` | [C919459](https://jlcpcb.com/partdetail/TexasInstruments-TPS61023DRLR/C919459) | Makes 5V for the motor and LEDs. |
| U10 | Level Shifter | SN74AHCT1G125DCKR | 1 | SMD | In assembly quote | `Package_TO_SOT_SMD:SOT-353_SC-70-5` | [C350557](https://www.lcsc.com/product-detail/C350557.html) | Boosts the LED data signal to 5V. |
| Q1 | MOSFET | 2N7002 | 1 | SMD | In assembly quote | `Package_TO_SOT_SMD:SOT-23` | [C8545](https://jlcpcb.com/partdetail/9040-2N7002/C8545) | Sends the PWM signal to the motor driver. |
| J1 | USB-C Port | HRO TYPE-C-31-M-12 | 1 | SMD | In assembly quote | `Connector_USB:USB_C_Receptacle_HRO_TYPE-C-31-M-12` | [C165948](https://jlcpcb.com/partdetail/C165948) | Charging and firmware uploads. |
| L1 | Inductor 1.5uH | Sunlord SWPA4030S1R5NT | 1 | SMD | In assembly quote | `Inductor_SMD:L_Sunlord_SWPA4030S` | [C42100](https://jlcpcb.com/partdetail/Sunlord-SWPA4030S1R5NT/C42100) | Used by the 3.3V regulator. |
| L5 | Inductor 1uH | Sunlord SWPA4030S1R0NT | 1 | SMD | In assembly quote | `Inductor_SMD:L_Sunlord_SWPA4030S` | [C42193](https://lcsc.com/product-detail/Power-Inductors_Sunlord-SWPA4030S1R0NT_C42193.html) | Used by the 5V converter. |
 
<details>
<summary><strong>Click here to hide/show capacitors and resistors</strong></summary>
 
All of these are 0805 SMD parts, and their cost is included in the assembly quote.
 
| **Ref.** | **Value** | **Qty** | **KiCad Footprint** | **Supplier/Purchase Link** |
|---|---|:---:|---|---|
| C4, C6, C14, C21 to C37 | 100nF | 20 | `Capacitor_SMD:C_0805_2012Metric` | [C49678](https://jlcpcb.com/partdetail/YAGEO-CC0805KRX7R9BB104/C49678) |
| C16, C17, C18 | 10nF | 3 | `Capacitor_SMD:C_0805_2012Metric` | [C1710](https://www.lcsc.com/product-detail/C1710.html) |
| C1, C15 | 1uF | 2 | `Capacitor_SMD:C_0805_2012Metric` | [C28323](https://jlcpcb.com/partdetail/29074-CL21B105KBFNNNE/C28323) |
| C19 | 4.7uF | 1 | `Capacitor_SMD:C_0805_2012Metric` | [C1779](https://www.lcsc.com/product-detail/C1779.html) |
| C2, C3, C5, C7, C8, C9, C10, C13, C20 | 10uF | 9 | `Capacitor_SMD:C_0805_2012Metric` | [C15850](https://jlcpcb.com/partdetail/16532-CL21A106KAYNNNE/C15850) |
| C11, C12 | 22uF | 2 | `Capacitor_SMD:C_0805_2012Metric` | [C45783](https://www.lcsc.com/product-detail/C45783.html) |
| R18 | 100 ohm | 1 | `Resistor_SMD:R_0805_2012Metric` | [C17408](https://www.lcsc.com/product-detail/C17408.html) |
| R23 | 330 ohm | 1 | `Resistor_SMD:R_0805_2012Metric` | [C17630](https://www.lcsc.com/product-detail/C17630.html) |
| R3, R4 | 1.8k | 2 | `Resistor_SMD:R_0805_2012Metric` | [C17398](https://www.lcsc.com/product-detail/C17398.html) |
| R1, R2 | 5.1k | 2 | `Resistor_SMD:R_0805_2012Metric` | [C27834](https://www.lcsc.com/product-detail/C27834.html) |
| R5, R11 to R17, R20, R21 | 10k | 10 | `Resistor_SMD:R_0805_2012Metric` | [C17414](https://www.lcsc.com/product-detail/C17414.html) |
| R6 | 62k | 1 | `Resistor_SMD:R_0805_2012Metric` | [C17783](https://www.lcsc.com/product-detail/C17783.html) |
| R10 | 75k | 1 | `Resistor_SMD:R_0805_2012Metric` | [C17819](https://www.lcsc.com/product-detail/C17819.html) |
| R19, R22, R24 | 100k | 3 | `Resistor_SMD:R_0805_2012Metric` | [C149504](https://www.lcsc.com/product-detail/C149504.html) |
| R7, R8 | 470k | 2 | `Resistor_SMD:R_0805_2012Metric` | [C17709](https://www.lcsc.com/product-detail/C17709.html) |
| R9 | 1M | 1 | `Resistor_SMD:R_0805_2012Metric` | [C17514](https://www.lcsc.com/product-detail/C17514.html) |
 
</details>
 
#### Soldered by Hand
 
| **Ref.** | **Component** | **Exact Part** | **Qty** | **Type** | **Est. Cost** | **KiCad Footprint** | **Supplier/Purchase Link** | **Purpose/Notes** |
|:--------:|---------------|----------------|:-------:|:--------:|---------------:|---------------------|----------------------------|-------------------|
| D1 to D16 | Addressable LEDs | SK6812MINI-E | 25 | SMD (reverse mount) | $2.00 ($0.08 x 25) | `LED_SMD:LED_SK6812MINI-E_3.2x2.8mm_P1.5mm_ReverseMount` | [LCSC](https://www.lcsc.com/product-detail/C5149201.html) | Show battery level and speed. Only 16 are needed, the rest are spares. |
| SW1 | BOOT Button | 6mm tactile button (20 pack) | 1 | Through-Hole | $2.50 (pack) | `Button_Switch_THT:SW_PUSH_6mm` | [Adafruit](https://www.adafruit.com/product/367) | Backup for uploading firmware. |
| J4 | Battery Connector | JST S2B-PH-K-S | 1 | Through-Hole | $0.10 | `Connector_JST:JST_PH_S2B-PH-K_1x02_P2.00mm_Horizontal` | [LCSC](https://www.lcsc.com/product-detail/C173752.html) | Connects the battery. |
| J2, J3, J5, J6, EncoderHeader1, MainSwitch1 | Pin Headers | 0.1" male header strips (10 pack) | 1 | Through-Hole | $4.95 (pack) | `Connector_PinHeader_2.54mm` (1x02, 1x03, 1x04) | [Adafruit](https://www.adafruit.com/product/392) | Connections for the wired parts. |
 
#### Wired Parts
 
| **Connects To** | **Component** | **Exact Part** | **Qty** | **Est. Cost** | **Supplier/Purchase Link** | **Purpose/Notes** |
|:---:|---|---|:---:|---:|---|---|
| J4 | Battery | Adafruit 2000mAh 3.7V LiPo | 1 | $12.50 | [Adafruit](https://www.adafruit.com/product/2011) | Powers the fan. |
| J3 | Fan Motor | DC Toy / Hobby Motor, 130 Size | 1 | $1.95 | [Adafruit](https://www.adafruit.com/product/711) | Spins the blades. |
| J3 | Motor Driver | Adafruit MOSFET Driver (5648) | 1 | $3.95 | [Adafruit](https://www.adafruit.com/product/5648) | Powers the motor from the PCB signal. |
| J2 | IR Receiver | Vishay TSOP38238 | 1 | $0.80 | [LCSC](https://www.lcsc.com/product-detail/C141632.html) | Receives the remote signal. |
| EncoderHeader1 | Rotary Encoder | Bourns PEC11R-4220F-S0024 | 1 | $1.58 | [LCSC](https://www.lcsc.com/product-detail/C143797.html) | Speed control and motor on/off. |
| Encoder | Knob | 6mm set screw knob | 1 | | [Adafruit](https://adafruit.com/product/5527) | Goes on the encoder shaft. |
| MainSwitch1 | Power Switch | SPDT slide switch | 1 | $0.95 | [Adafruit](https://www.adafruit.com/product/805) | Turns the fan on and off. |
 
### Estimated Fan Cost
#### Does not include tools/additional parts like screws, filament, etc.
 
> The PCB components are assembled by JLCPCB, except for the LEDs and through-hole parts.
 
| **Category** | **Estimated Cost** |
|---|---:|
| PCB (5 boards) and assembly (2 boards) | $55 to $70 |
| Hand soldered and wired parts, including battery | About $31 |
| **Main Fan Components Total** | **About $86 to $101** |
 
The IR remote is a separate project. Its main components cost about $20.80, and the full breakdown is in [its repo](https://github.com/StarCoder369/Custom-IR-Remote).
 
### Other Tools/Parts
 
| **Component** | **Exact Part** | **Qty** | **Est. Cost** | **Purchase Link** | **Purpose/Notes** |
|---|---|:---:|---:|---|---|
| Soldering Iron | PINECIL - Smart Mini Portable Soldering Iron (Version 2) | 1 | $25.99 | [Pinecil Store](https://pine64.com/product/pinecil-smart-mini-portable-soldering-iron/) | Soldering the hand soldered parts |
| Wire | 26 AWG silicone wire | | | [Adafruit](https://www.adafruit.com/product/1877) | Wiring the switch, encoder, IR receiver and motor |
| Jumper Wires | Female to female jumper wires | 1 pack | | [Jameco](https://www.jameco.com/z/266-Adafruit-Industries-Premium-Female-Female-Jumper-Wires-40-X-6_2500735.html) | Plugging parts onto the headers |
| Soldering Iron Tips | | | | | |
| Glue | | | | | |
| Heat-Set Inserts | | | | | |
| Screws | | | | | |
 
**Other tools total: TBD**
 
### 3D Printing Costs
 
> The case, blades and guard are not finalized yet, so these are empty for now.
 
| **Part** | **Filament Usage** | **Printing Time (Normal speed)** | **Est. Cost ($18/kg)** | **Purpose/Notes** |
|---|:---:|:---:|:---:|---|
| Base | | | | |
| Base Lid | | | | |
| Stem and Motor Mount | | | | |
| Fan Blades | | | | |
| Fan Guard | | | | |
 
**3D Printing Costs Total: TBD**
 
**Final Estimated Total: TBD**
 
*Prices are estimates and may change. Shipping and taxes have not been included. Most discounts have also not been considered.*
 
 
</details>
 
---
 
<details open><summary><h2 id="about-parts-selected"> About Parts Selected </h2></summary>
 
### Microcontroller
I went with the ESP32-C3 module since it has native USB, so I can upload code straight over the USB-C port. It also has Wi-Fi and Bluetooth for possible features later.
 
### Battery
A 2000mAh LiPo with built in protection. The goal is at least 20 minutes of runtime on medium speed. I still need to test how long it actually lasts.
 
### Motor
I'm printing my own blades, so I'm using a bare DC motor instead of buying a ready made fan.
 
### Motor Driver
The PCB only sends out a PWM signal, so a small MOSFET driver board does the job of actually powering the motor.
 
### Soldering Iron
I've put the Pinecil in the BOM, but most soldering irons will work.
 
### PCB
The PCB is being ordered from JLCPCB, which also solders most of the surface mount parts. Some of them have pads underneath and are very hard to solder with just an iron.
 
### Screws
Not finalized yet.
 
### Heat-Set Inserts
Not finalized yet.
 
</details>
 
---
 
<details open>
<summary><h2 id="schematic-details"> Schematic Details </h2></summary>
 
Refer to the [Schematic Screenshots](#schematic) to see the images of the schematic.
 
### Power
 
USB-C ➜ ESD protection ➜ BQ24074 charger ➜ VSYS ➜ 3.3V (logic) and 5V (motor and LEDs)
 
The LiPo battery connects to the charger. It charges at about 0.5A, and the USB input is limited to about 0.9A.
 
### Microcontroller Pins
 
**Rotary Encoder A** - *ENC_A* ➜ IO3
 
**Rotary Encoder B** - *ENC_B* ➜ IO4
 
**Rotary Encoder Switch** - *ENC_SW* ➜ IO20
 
**IR Receiver** - *IR_OUT* ➜ IO5
 
**Motor PWM (through Q1)** - *FAN_PWM_G* ➜ IO6
 
**Fan Speed Signal (not used with this motor)** - *FAN_TACH* ➜ IO7
 
**Charging Status** - *CHG* ➜ IO10
 
**LED Data** - *LED_DATA* ➜ IO1
 
**Battery Voltage** - *VBAT_SENSE* ➜ IO0
 
**BOOT Button** - *BOOT* ➜ IO9
 
**Spare** - *GPIO21_SPARE* ➜ IO21
 
### Connectors
 
| Connector | Pin 1 | Pin 2 | Pin 3 | Pin 4 |
|---|---|---|---|---|
| J2 (IR Receiver) | VS | GND | OUT | |
| J3 (Motor Driver) | GND | 5V | Unused | PWM |
| J4 (Battery) | + | GND | | |
| J5 (LED Expansion) | GND | Data | 5V | |
| J6 (Spare) | GND | IO21 | | |
| EncoderHeader1 | GND | A | B | Switch |
| MainSwitch1 | VSYS | Enable (switch middle leg) | GND | |
 
</details>
 
---
 
<details open>
<summary><h2 id="downloading-instructions">Downloading Instructions</h2></summary>
 
You can either use the quick links or navigate to the file in the repository.
 
### CAD
The CAD files will be in the _CAD_ folder once the case is finished.
 
### Firmware
 
You can find the firmware in the _Firmware_ folder. It is still being worked on.
 
### PCB
You can find all the PCB files in the _PCB_ folder. This includes the source files, along with a *Gerbers* folder containing the Gerber files.
 
</details>
 
---
 
<details open>
<summary><h2 id="details-for-3d-printing">Details for 3D Printing</h2></summary>
 
This section will be filled in once the case is done.
 
**Important:** The blades spin very fast. Print them in a tough material like PETG, check them for cracks, and always use a guard.
 
### Recommended Printing Settings
 
> These will be added after test prints.
 
**Infill %:**
 
**Infill Type:**
 
### Orientation
 
[Print orientation screenshots will go here later]
 
</details>
 
---
 
<details open>
<summary><h2 id="additional-info">Additional Information</h2></summary>
 
The fan is powered by a single cell LiPo battery and charges over USB-C. The PCB sits flat under the top of the base with the components facing down, and the LEDs shine up through holes in the board.
 
<details>
<summary><strong>Dimensions</strong></summary>
 
These are the planned sizes, and they might change.
 
- The base is about 4in x 4in, and 2in tall
- The total height is about 7 to 9in
- The PCB is 90mm x 70mm, with M3 mounting holes spaced 78.75mm x 58.75mm apart
 
</details>
 
<details>
<summary><strong>Details about the case</strong></summary>
 
The case isn't finalized yet. Some things it needs to do:
 
- Have windows above the two rows of LEDs
- Let the IR receiver see out of the front
- Leave room for the ESP32 antenna, which hangs about 5mm past the edge of the PCB
- Give easy access to the USB-C port
- Keep the base weighted so the fan doesn't tip over
- Give the remote a place to stick on, using its magnets
 
</details>
 
<details>
<summary><strong>How the IR Remote works</strong></summary>
 
The remote has 7 buttons: power, speed down, speed up and four presets. Each one sends its own code, and the fan checks incoming signals for those codes.
 
There is a power switch on the fan itself. This is the real power switch, and switching it off also switches off the IR receiver. The power button on the remote only turns the motor off.
 
</details>
 
<details>
<summary><strong>ESP32-C3-WROOM-02 (Microcontroller)</strong></summary>
 
This is the microcontroller used in the fan.
 
- It comes as a module with the antenna built in, so I didn't have to design any radio circuitry
- It can be programmed directly over USB
- It has Wi-Fi and Bluetooth
 
</details>
 
<details>
<summary><strong>PCB</strong></summary>
 
- The PCB was created in KiCad.
- It is 90mm x 70mm.
- It is a two layer PCB.
- A GND plane fills the board.
- Most surface mount parts are assembled by JLCPCB, while the LEDs, button and connectors are soldered by hand.
- It has five test points: VSYS, battery, 3.3V, 5V and GND.
 
</details>
</details>
 
---
 
---
 
<details open>
<summary><h2 id="assembly">Assembly</h2></summary>
 
Once all the parts have arrived and the 3D printed pieces are ready, you can start putting the fan together. Make sure you have everything before starting.
 
### 1. Prepare the PCB
 
1. Make sure you have all the components listed in the [BOM](#bom).
2. Solder the 16 LEDs. The notched leg is ground. Touch each leg only briefly, since they overheat easily.
3. Solder the BOOT button, battery connector and pin headers.
4. Double-check all solder joints and make sure there are no accidental solder bridges.
5. With no battery connected, plug in USB and switch the fan on.
6. Check the test points with a multimeter, using TP5 as ground. TP1 should be about 4.4V, TP3 about 3.3V and TP4 about 5V.
 
**Important:** Do not connect the battery yet. Check the battery plug's polarity with a multimeter first. Positive must go to pin 1 of J4.
 
### 2. Install the PCB
 
1. Wire up the switch, encoder, IR receiver and motor driver using the [connector table](#schematic-details).
2. Mount the PCB under the top of the base, with the components facing down.
3. Make sure the LEDs line up with their windows.
4. Make sure the USB-C port and IR receiver line up with their openings.
 
### 3. Install the Motor, Blades and Battery
 
1. Mount the motor on the stem and run its two wires down to the motor driver.
2. Fit the blades tightly onto the motor shaft and attach the guard.
3. Place the battery in the base, making sure nothing presses into it.
4. Connect the battery to J4.
 
### 4. Install the Heat-Set Inserts
 
This step will be added once the case is finalized.
 
### 5. Close the Case
 
1. Put the bottom of the base on.
2. Make sure no wires are pinched and no metal is near the antenna.
3. Check that the knob and power switch move freely.
 
</details>
 
---
 
<details open>
<summary><h2 id="flashing-the-firmware">Flashing the Firmware</h2></summary>
 
The fan uses an ESP32-C3, which is programmed directly over USB-C.
 
### Required Tools
 
- USB-C data cable
- Computer
- Arduino IDE
- Firmware from the `Firmware` folder
 
### 1. Install the Arduino IDE
 
1. Download the [Arduino IDE](https://www.arduino.cc/en/software).
2. Open the Arduino IDE.
3. Navigate to **File → Preferences**.
4. Find the **Additional Boards Manager URLs** field.
5. Add the following URL:
 
`https://espressif.github.io/arduino-esp32/package_esp32_index.json`
 
6. Click OK.
 
### 2. Install ESP32 Board Support
 
1. Navigate to **Tools → Board → Boards Manager**.
2. Search for `esp32`.
3. Find the package by Espressif Systems.
4. Click Install.
5. Wait for it to install, since it might take some time.
 
### 3. Connect the Fan over USB
 
1. Connect the fan to your computer with a USB-C data cable.
2. Switch the fan on. The microcontroller has no power while the switch is off.
 
### 4. Configure the Arduino IDE
 
1. Open the firmware from the `Firmware` folder.
2. Navigate to **Tools → Board**.
3. Select **ESP32C3 Dev Module**.
4. Set **USB CDC On Boot** to **Enabled**.
5. Select the fan's port under **Tools → Port**.
 
### 5. Upload the Firmware
 
1. Click the **Verify** button (checkmark) to compile the firmware.
2. If compilation succeeds, click **Upload**.
3. Wait for the upload process to finish.
 
If the upload fails, switch the fan off, hold the BOOT button, switch it back on, let go of the button, and try again.
 
### 6. Test the Fan
 
1. Turn the knob and check that the speed changes.
2. Press the knob and check that the motor turns on and off.
3. Check that both LED rows work.
4. Test each button on the IR remote.
 
If everything works correctly, then that's great!
 
</details>
 
---
 
<details open>
<summary><h2 id="credits">Credits</h2></summary>
The case is being modeled in Onshape.
 
The schematic and PCB were designed in KiCad.
 
Links to all components can be found in the [BOM](#bom)
</details>
 
