# HOBBYWING_XROTORF7CON for INAV

Currently, there is **no official** support for the HOBBYWING_XROTORF7CON in INAV, but we can work around this limitation using a compatible firmware which is FLYWOOF7DUAL as the HOBBYWING manual suggests.

![manual](imgs/manual.jpeg)

## Building

1. Clone the INAV repository and navigate to the desired version:
   ```
   git clone https://github.com/iNavFlight/inav.git
   cd inav
   git checkout 8.0.1
   ```
2. Build the firmware for the FLYWOOF7DUAL target:
   ```
   mkdir build && cd build
   cmake .. && make FLYWOOF7DUAL
   ```
3. If the build is successful, you will find the firmware file `inav_8.0.1_FLYWOOF7DUAL.hex` in the `build` directory.

## Adding the Barometer

1. Open the `target.h` file for the FLYWOOF7DUAL target:
   ```
   inav/src/main/target/FLYWOOF7DUAL/target.h
   ```
2. Add the following define to enable the DPS310 barometer:
   ```
   #define USE_BARO_DPS310
   ```
3. Comment out the other barometer definitions:
   ```
   // #define USE_BARO_BMP280
   // #define USE_BARO_MS5611
   ```
4. (Optional) Add additional custom defines if needed:
   ```
   /*** CUSTOM ***/
   #define USE_RX_MSP
   #define USE_MSP_RC_OVERRIDE
   ```
5. Rebuild the firmware:
   ```
   cd build
   make FLYWOOF7DUAL
   ```

## Flashing the Firmware

1. Put the flight controller into DFU mode by holding the boot button and connecting it via USB.
2. Open the INAV Configurator and navigate to the Firmware Flasher.
3. Load the firmware file `inav_8.0.1_FLYWOOF7DUAL.hex` from the `build` folder.
4. Click "Flash Firmware" to upload the firmware.

## Known Issues

- **IMU Orientation Issue**: The roll angle appears flipped. To fix this:
  1. Open the "Alignment Tool" in the INAV Configurator.
  2. Set the roll alignment to `-180` degrees.
  3. Save and reboot the flight controller.

- **Barometer Failsafe**: Barometer icon is red, to fix:
  1. Open the "Configuration" in the INAV Configurator.
  2. At "Sensors & Buses" tab select `DPS310` as barometer.





