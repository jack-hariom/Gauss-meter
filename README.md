# Gauss-meter
**Arduino Gauss Meter with A49E Hall Sensor and OLED Display**
**Overview**
This project implements a precise Gauss meter using an Arduino, a 49E Hall Effect sensor, and a 0.96-inch I2C OLED display. It measures DC magnetic fields and displays the magnetic flux density in Gauss units with stable and responsive readings. A potentiometer allows fine zero (null) voltage adjustment to calibrate the sensor offset.

**Features**
* Accurate DC magnetic field measurement using A49E Hall sensor (2.47 mV/Gauss)

* Real-time magnetic field display on a crisp 128x64 OLED screen

* Potentiometer-controlled fine zero adjustment for precise nulling of sensor offset

* Noise reduction by averaging multiple ADC samples for stable readings

* Rounded Gauss value display without jitter for easy reading (integer Gauss)

* Serial monitor output showing sensor voltage, zero offset, and Gauss

* Industry-style modular and maintainable code structure

**Hardware**
* Arduino Uno, Nano, or compatible microcontroller

* A49E Hall effect sensor connected to analog input A0

* 10k potentiometer connected to analog input A1 for zero adjustment

* 0.96-inch I2C OLED (SSD1306 controller) on SDA/SCL pins (A4/A5 on Uno/Nano)

* Powered by two lithium-ion cells (7.4V nominal) with integrated BMS, supplying regulated 5V to Arduino and peripherals for stable, portable operation

**Power Supply**
* Two lithium-ion cells in series supply power with a Battery Management System (BMS) for safe charging, discharging, and protection

* Provides consistent voltage for long operating time and device portability

* Ensure an appropriate DC-DC converter or voltage regulator steps down battery voltage to Arduino operating voltage (5V)

**Calibration & Adjustment**
* BASE_NULL_VOLTAGE sets the nominal zero-Gauss sensor output voltage (default 2.5V)

* POT_FINE_RANGE controls potentiometer range for zero offset adjustment (±0.025V)

* SENSOR_SENSITIVITY configured for 2.47 mV/Gauss sensitivity of A49E sensor

* Adjust potentiometer knob to calibrate zero reading in absence of magnetic field

**Software Structure**
* Raw sensor data is averaged over 16 ADC samples to reduce noise

* Potentiometer input is mapped for precise fine zero offset control

* Magnetic field calculated from adjusted sensor voltage and sensitivity

* Display shows integer Gauss values for consistent, flicker-free reading

* Serial port outputs details for monitoring, diagnostics, and logging

**Usage**
1. Connect all hardware as described.

2. Upload the Arduino code to your board.

3. Power the device using lithium-ion battery pack with BMS.

4. Use the potentiometer to zero the Gauss reading with no magnetic field present.

5. Read magnetic field strength on the OLED and Serial Monitor.

6. For industrial or high-accuracy applications, perform periodic calibration with known reference magnets.

**License**
Released under the MIT License - free to use and modify.

**Acknowledgments**
Adafruit for SSD1306 OLED libraries

Arduino community and tutorials for project inspiration
