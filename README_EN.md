# PS4 / PS5 NOR & SYSCON + PS3 / PS4 / PS5 UART rig from a YD-RP2040

[Bahasa Indonesia](README.md)

A free rig built on the **YD-RP2040** board to read and write **PS4 & PS5 NOR**, repair the **PS4 SYSCON**, and read **PS3 / PS4 / PS5 UART**. The rig is used together with the **Admiral Revert Pro** app.

> The rig firmware only works with the official Admiral app. It cannot be used with other tools or firmware.

## Download the app

| Platform | Download |
|---|---|
| Android (APK) | [Admiral Revert Pro 1.1.53 for Android](https://admiral-chat-api.enggaps.workers.dev/content/media/content/admiral-revert-pro-1.1.53.apk) |
| Windows | Admiral Revert Pro for Windows (coming soon) |

Register a free account from inside the app: enter your name/shop, phone/WhatsApp number, address and a photo, then wait for admin approval. The app unlocks automatically once approved.

## Full build guide

Parts list, illustrated pinout, UART wiring, cabling rules and safety steps are in the article (Indonesian):
**https://admiral-game.com/artikel/rakit-rig-nor-syscon-uart-ps3-ps4-ps5-yd-rp2040**

The NOR rig and the SYSCON rig are two separate boards. Use one rig per job.

### NOR rig (+ UART)

| YD-RP2040 pin | Function | Connect to |
|---|---|---|
| GP2 | CLK / SCK | NOR chip SCK (CLK) |
| GP3 | SI (MOSI) | NOR chip SI / DI |
| GP4 | SO (MISO) | NOR chip SO / DO |
| GP5 | CS# | NOR chip CE# / CS# |
| 3V3 | Chip power | Chip VCC through a Schottky diode (anode on 3V3, cathode on VCC) |
| GND | Ground | Console GND |
| GP1 (optional) | UART RX | Console UART TX, or EMC TX |
| GP0 (optional) | UART TX | EMC RX (only for the EMC error log) |

For 3.3 V NOR chips only (PS4 SPI and PS5 W25Q16JV). The console must be unplugged from mains power.

![NOR rig](https://admiral-game.com/uploads/public/artikel/rakit-rig-yd-rp2040/rig_nor_yd_rp2040.jpg)

### UART (pins are on the NOR rig, 115200 baud)

- **Recording the UART boot log:** one wire is enough, console UART TX to **GP1**, plus **GND**.
- **Reading the EMC error log (fault detection):** two wires, EMC TX to **GP1** and **GP0** to EMC RX, plus **GND**.

### SYSCON rig

| YD-RP2040 pin | Function | Connect to |
|---|---|---|
| GP0 | TOOL0 (2.2 kΩ pull-up to 3V3) | SYSCON TOOL0 |
| GP1, GP2, GP3, GP4 | SYSCON VDD supply (all four tied together) | SYSCON VDD |
| GP5 | N-channel MOSFET gate (e.g. AO3400A) | Drain to SYSCON VDD, Source to GND |
| GP6 | /RESET | SYSCON RESET |
| GND | Ground | Console GND |

Use a logic-level SOT-23 N-channel MOSFET and place it as close to the SYSCON as possible.

![SYSCON rig](https://admiral-game.com/uploads/public/artikel/rakit-rig-yd-rp2040/rig_syscon_yd_rp2040.jpg)

## Want something ready to use?

The **Fusion** rig is ready-made: PS4 SYSCON, UART, PS4 / PS5 NOR and PS3 NOR with a TSOP56 socket in one tested tool, just plug it in. For price and stock, contact [WhatsApp](https://wa.me/6285157606014) or [Facebook](https://web.facebook.com/enggaps). Details are in the Fusion section of the [article](https://admiral-game.com/artikel/rakit-rig-nor-syscon-uart-ps3-ps4-ps5-yd-rp2040).

## Links

- Article: https://admiral-game.com/artikel/rakit-rig-nor-syscon-uart-ps3-ps4-ps5-yd-rp2040
- Repository: https://github.com/enggaps/nor-syscon-uart-ps3-ps4-ps5-yd-rp2040
- Facebook: https://web.facebook.com/enggaps
- WhatsApp: https://wa.me/6285157606014
