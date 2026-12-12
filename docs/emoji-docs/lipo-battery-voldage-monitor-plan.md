# Monitoring LiPo Battery Voltage Using Raspberry Pi Pico 2 W

## 1. Objective

Add continuous battery-voltage monitoring to the existing Raspberry Pi Pico 2 W project.

The Pico will measure the voltage of the LiPo battery connected to the MP2636 Power Booster & Charger Module and make that information available to the existing project software.

The monitoring circuit will not interfere with the normal charging or power-boosting functions.

## 2. Existing hardware

| Component | Specification |
|---|---|
| Battery | Core Electronics protected LiPo |
| Battery voltage | 3.7V nominal, 4.2V fully charged |
| Battery capacity | 1100mAh |
| Battery connector | 2-pin JST-PH, 2.0mm |
| Power module | MP2636 Power Booster & Charger |
| Module output | 5V USB-A |
| Controller | Raspberry Pi Pico 2 W |
| Connection | USB-A to micro-USB |

## 3. Proposed circuit

A voltage divider will reduce the battery voltage to a safe level for the Pico's analogue input.

Two 100kΩ resistors will divide the battery voltage by two.

At the maximum battery voltage of 4.2V, the Pico will receive approximately 2.1V.

### Components required

| Component | Quantity | Specification |
|---|---:|---|
| Resistor | 2 | 100kΩ, preferably 1% tolerance |
| Capacitor | 1 | 100nF ceramic (optional, for noise filtering) |
| JST-PH breakout/Y adapter | 1 | 2-pin, 2.0mm, compatible with existing battery and module connectors |
| SPST switch or removable jumper | 1 | To disconnect the monitoring circuit when the Pico is unpowered |
| Jumper wires | As needed | Suitable for breadboard connections |
| Breadboard or terminal adapter | 1 | For solderless assembly |

The two resistors consume approximately 21µA when connected to a fully charged battery.

## 4. Electrical connections

### Battery connections

The MP2636 board has clearly marked battery connections:

- BAT+ = Battery positive
- BAT- = Battery negative

Use a compatible JST-PH inline breakout or Y-adapter to access these connections without cutting or soldering the original battery cable.

Do not rely on wire colours alone. Verify connector polarity before connecting anything.

### Voltage divider

Connect the components as follows:

Battery BAT+ → SPST switch → 100kΩ resistor → ADC measurement point.

From the ADC measurement point:

- Connect a second 100kΩ resistor to BAT-.
- Connect the Pico ADC input to this same measurement point.
- Optionally connect a 100nF capacitor between the measurement point and BAT-.

### Pico connections

| Pico connection | Physical pin | Purpose |
|---|---:|---|
| GP26 / ADC0 | 31 | Measures divided battery voltage |
| AGND | 33 | Ground reference |

The BAT- connection and Pico AGND must share a common ground.

The MP2636 uses a common ground for its battery and USB output circuits. Verify continuity between BAT- and the USB output ground before connecting the monitoring circuit.

### Circuit diagram

```text
        MP2636 POWER MODULE
               
          BAT+
            |
            |
        SPST SWITCH
            |
            |
         100kΩ
            |
            +---------------- Pico GP26
            |
            +---------------- 100nF capacitor
            |                        |
         100kΩ                       |
            |                        |
            |                        |
          BAT- ---------------- Pico AGND
```

The capacitor is connected between the ADC measurement point and ground.

**Important:** Never connect BAT+ directly to a Pico GPIO or ADC pin. The battery can reach 4.2V, which exceeds the Pico's permitted input voltage.

The switch must be ON for monitoring and OFF before disconnecting or powering down the Pico while the battery remains connected. This prevents the battery from feeding voltage into an unpowered Pico through its ADC input.

## 5. Raspberry Pi Pico 2 W software

Use the MicroPython `machine.ADC` interface to read GP26.

The ADC returns a reading between 0 and 65535.

The battery voltage is calculated by converting the ADC reading into voltage and multiplying by two to compensate for the voltage divider.

Example MicroPython code:

```python
from machine import ADC
import time

# Battery monitoring input: GP26 / ADC0
battery_adc = ADC(26)

# Voltage divider uses two equal 100k resistors
DIVIDER_RATIO = 2.0

# Nominal ADC reference voltage
ADC_REFERENCE = 3.3

# Calibration adjustment
CALIBRATION = 1.0


def read_battery_voltage():

    # Average multiple samples to reduce noise
    samples = 20

    total = 0

    for i in range(samples):
        total += battery_adc.read_u16()
        time.sleep_ms(5)

    average = total / samples

    # Convert ADC reading into voltage
    adc_voltage = (
        average / 65535
    ) * ADC_REFERENCE

    # Calculate original battery voltage
    battery_voltage = (
        adc_voltage * DIVIDER_RATIO * CALIBRATION
    )

    return battery_voltage


while True:

    voltage = read_battery_voltage()

    print("Battery voltage: {:.2f} V".format(voltage))

    time.sleep(5)
```

The ADC reference and resistor values are nominal. For better accuracy, compare the reported voltage against a multimeter reading and adjust the CALIBRATION value.

## 6. Interpreting battery voltage

Approximate voltage guide for a single-cell LiPo:

| Battery voltage | General indication |
|---|---|
| 4.20V | Fully charged |
| 4.00V | High charge |
| 3.90V | Good charge |
| 3.70V | Around nominal voltage |
| 3.50V | Low battery |
| 3.30V | Very low battery |

These readings are approximate. Battery voltage changes with load, temperature and charging conditions.

Voltage is not a linear measurement of remaining capacity. A more accurate battery-percentage estimate would require a suitable discharge curve for this particular battery and operating conditions.

## 7. Integration with the existing project

Once the voltage measurement is working, integrate `read_battery_voltage()` into the existing Pico software.

Possible uses:

- Display battery voltage on the project's web interface.
- Report battery voltage through the existing Wi-Fi connection.
- Generate a low-battery warning.
- Record battery voltage alongside existing sensor measurements.
- Track battery voltage over time.

The initial implementation should report voltage rather than attempting to calculate an exact percentage.

## 8. Safety considerations

- Do not modify or cut the original LiPo battery wiring.
- Do not short BAT+ and BAT-.
- Do not connect battery voltage directly to a Pico GPIO.
- Check polarity before connecting the JST-PH breakout.
- Ensure the voltage divider is connected correctly before powering up.
- Turn off the monitoring switch before disconnecting power from the Pico while leaving the battery connected.
- Preserve the existing MP2636 charging and protection arrangements.

## 9. Expected result

The Raspberry Pi Pico 2 W will be able to obtain a battery-voltage reading approximately every five seconds.

The reading can then be incorporated into the existing project software without requiring a separate battery-monitoring display or microcontroller.
