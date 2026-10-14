# Smart Solar Bank: Connections and How to Use

This guide covers the current **v2 build**: a 1S 3.7 V 5200 mAh pack, a power bank board, a CN3791 solar charger, an ESP32 and INA219 current sensors. It explains how to wire the system, upload the firmware, and read the live **SUNVOLT** dashboard on your phone.

> [!WARNING]
> **Connect the battery's red (+) wire last, every time.** If battery (−) ever touches an INA219 screw terminal, the full battery current flows through the 0.1 Ω shunt. The sensor maxes out at about 3.2 A and the dashboard shows **OVERCURRENT – DISCONNECT**.

---

## 1. Parts you need

| Part | Notes |
| --- | --- |
| ESP32 DevKit V1 | Board setting in the Arduino IDE: **ESP32 Dev Module** |
| INA219 module #1 (battery) | Address **0x40**. Leave the A0/A1 pads open. |
| INA219 module #2 (solar, *optional*) | Solder-bridge the **A0** pads to get address **0x41** |
| 1S Li-ion pack, 3.7 V 5200 mAh | Built-in BMS. Should read 3.0–4.2 V on a multimeter. |
| Power bank board (1S boost) | Gives a 5 V USB-A output and has a USB charging input |
| CN3791 solar charger | Version matched to your panels (6 V or 12 V) |
| 2 × 6 V solar panels | In parallel for a 6 V CN3791, in series for a 12 V one |
| USB LED or fan | Test load |
| Jumper wires, breadboard, multimeter | Use short, thick wires on the battery path |

---

## 2. Block diagram

```
                       ┌──────────────┐
  Solar panels (+) ───►│ INA219 #2    │──► CN3791 IN+          (optional sensor)
  Solar panels (−) ────┼──────────────┼──► CN3791 IN−
                       └──────────────┘
                                             CN3791 BAT+ ─┐
                                             CN3791 BAT− ─┼──────────────┐
                                                          │              │
  Battery red (+) ──► INA219 #1 VIN+ ──► VIN− ────────────┴─► Power bank B+
  Battery black (−) ───────────────────────────────────────► Power bank B−
          │                                                         │
          └──────► INA219 #1 GND                     USB-A 5 V ─────┴─► Load (LED / fan)

  INA219 #1 and #2 (in parallel) ── VCC→3V3 · GND→GND · SDA→D21 · SCL→D22 ── ESP32
  ESP32 ── Wi-Fi "SmartSolarBank" ── Phone → http://192.168.4.1
```

INA219 #1 sits **in series** on the battery's positive wire. Every milliamp going into or out of the pack passes through its shunt, so one sensor measures charging and discharging. Charging shows as a negative current.

---

## 3. Wiring tables

### 3a. Sensors to ESP32 (I²C bus)

| # | From | To |
| :-: | --- | --- |
| 1 | INA219 #1 **VCC** | ESP32 **3V3** |
| 2 | INA219 #1 **GND** | ESP32 **GND** |
| 3 | INA219 #1 **SDA** | ESP32 **D21** |
| 4 | INA219 #1 **SCL** | ESP32 **D22** |
| 5 | ESP32 micro-USB | Laptop or 5 V USB supply |

If you fit the solar sensor, wire INA219 #2's VCC, GND, SDA and SCL to the same four ESP32 pins, in parallel with sensor #1.

### 3b. Battery side

| # | From | To |
| :-: | --- | --- |
| 6 | Battery **black (−)** | Power bank **B−** |
| 7 | Battery **black (−)** | INA219 #1 **GND** pin |
| 8 | INA219 #1 **VIN−** | Power bank **B+** |
| 9 | Battery **red (+)** | INA219 #1 **VIN+** (connect this **last**) |

### 3c. Solar side

| # | From | To |
| :-: | --- | --- |
| 10 | CN3791 **BAT+** | Same point as power bank B+ (INA219 #1 VIN−) |
| 11 | CN3791 **BAT−** | Same point as battery (−) and power bank B− |
| 12 | Panels **(+)** | CN3791 **IN+**, or INA219 #2 **VIN+** if the solar sensor is fitted |
| 13 | INA219 #2 **VIN−** *(if fitted)* | CN3791 **IN+** |
| 14 | Panels **(−)** | CN3791 **IN−** |

> [!NOTE]
> Battery (−) goes to **only** three places: power bank B−, CN3791 BAT− and INA219 GND. It never goes to a green screw terminal. Many CN3791 boards have no reverse-polarity protection, so check BAT+ and BAT− with a multimeter before connecting them.

---

## 4. Uploading the firmware

1. Install the **Arduino IDE** and the **ESP32 board package** (Espressif).
2. In Library Manager, install **Adafruit INA219**. It also installs Adafruit BusIO.
3. Select **Tools → Board → ESP32 Dev Module** and the right COM port.
4. Test in stages, and move on only when each step passes:

| Step | Sketch | What you should see on the Serial Monitor (115200 baud) |
| :-: | --- | --- |
| 1 | `firmware/blink_test` | The LED blinks and "ESP32 is alive!" prints |
| 2 | `firmware/i2c_scanner` | `Found 0x40` (plus `Found 0x41` if the solar sensor is fitted) |
| 3 | `firmware/sunvolt` | `SUNVOLT starting...`, `Battery INA219 (0x40) found.`, then a reading every second |

If the upload stops at "Connecting….", hold the **BOOT** button on the ESP32 until the upload starts.

---

## 5. Using the dashboard

1. Power the ESP32 from a laptop or any 5 V USB supply.
2. On your phone, join Wi-Fi **`SmartSolarBank`**. The password is **`solar1234`**.
3. **Turn mobile data off.** Otherwise the phone may try to load the page over mobile data, and it won't open.
4. Open a browser and go to **http://192.168.4.1**.

No internet connection or app is needed. The ESP32 serves the page and draws the graphs itself.

### What the dashboard shows

| Item | Meaning |
| --- | --- |
| **Battery voltage** | Pack voltage measured at INA219 #1 |
| **Current** | Positive means discharging (powering the load). Negative means charging. |
| **Power** | Voltage × current, in watts |
| **State of charge (%)** | Estimated from the resting voltage, corrected for voltage sag under load |
| **Time left** | Estimated hours of runtime at the present discharge current |
| **Energy in / out / solar (Wh)** | Running totals since power-on or the last reset |
| **Solar tiles** | Panel voltage, current and power. Shows "no sensor" if INA219 #2 isn't fitted. |
| **Graphs** | The last **30 minutes**, one point every 5 s. The history fills in as soon as the page opens. |

### Buttons and pages

| Action | How |
| --- | --- |
| Download readings as a spreadsheet | **Download CSV**, or open `http://192.168.4.1/history.csv` |
| Start the Wh counters from zero | **Reset energy counters** |
| Raw live data (JSON) | `http://192.168.4.1/data` |

### Status messages

| Status | What it means | What to do |
| --- | --- | --- |
| **IDLE** | Less than 20 mA flowing | Normal with nothing plugged in |
| **DISCHARGING** | The pack is powering the load | Normal |
| **CHARGING** | The pack is charging from the USB input | Normal |
| **SOLAR CHARGING** | Charging, and the solar sensor sees more than 20 mA from the panels | Normal |
| **LOW BATTERY** | Resting voltage is below 3.30 V | Recharge before using it again |
| **NO BATTERY** | Less than 1.5 V at the sensor | Check that battery (+) is on VIN+ and battery (−) is on GND |
| **OVERCURRENT – DISCONNECT** | Current is at the sensor's ~3.2 A limit | Disconnect now. Battery (−) is probably on VIN−. |
| **SENSOR NOT FOUND** | The ESP32 can't see INA219 #1 | Check VCC→3V3, GND, SDA→D21, SCL→D22 |

If a sensor wire comes loose and is reconnected, the firmware retries every 3 s, so you don't need to reboot.

---

## 6. Everyday use

| You want to… | Do this |
| --- | --- |
| **Power a load** | Plug the LED or fan into the power bank board's **USB-A** port |
| **Charge from the mains** | Plug a phone charger into the board's **micro-USB / Type-C** input |
| **Charge from the sun** | Put the panels in direct sunlight. The CN3791 charges the pack. |
| **Watch it live** | Keep the dashboard open. Values update about once a second. |
| **Save a test run** | Run for up to 30 minutes, then tap **Download CSV** |

> [!CAUTION]
> Phone fast-charging from this bank currently **drops out**. A phone draws more current than the 0.1 Ω shunt and jumper wires can carry without the voltage sagging. Use an LED or fan for demos. See [troubleshooting.md](troubleshooting.md).

---

## 7. Settings you might change

These are at the top of `firmware/sunvolt/sunvolt.ino`:

| Setting | Default | Change it when… |
| --- | --- | --- |
| `AP_SSID` / `AP_PASS` | `SmartSolarBank` / `solar1234` | You want your own Wi-Fi name or password (8+ characters) |
| `PACK_CAPACITY_MAH` | `5200` | You use a different pack |
| `PACK_RESISTANCE_OHM` | `0.15` | You measure your own: (idle V − loaded V) ÷ load A |
| `CURRENT_SIGN` | `1.0` | CHARGING and DISCHARGING look swapped (set it to `-1.0`) |
| `SOLAR_SIGN` | `1.0` | Solar current reads negative in sunlight (set it to `-1.0`) |
| `LOW_CELL_V` | `3.30` | You want the low-battery warning earlier or later |

---

## 8. Safety checklist

- [ ] Battery reads 3.0–4.2 V on a multimeter before you connect it
- [ ] Battery (−) is only on B−, CN3791 BAT− and INA219 GND
- [ ] CN3791 BAT+ and BAT− checked with a multimeter, since there may be no reverse protection
- [ ] Battery red (+) connected **last** and disconnected **first**
- [ ] Never leave the pack charging unattended
- [ ] Unplug the battery if anything gets hot or smells

For problems not covered here, see [troubleshooting.md](troubleshooting.md). For the parts list and photos, see [hardware.md](hardware.md).
