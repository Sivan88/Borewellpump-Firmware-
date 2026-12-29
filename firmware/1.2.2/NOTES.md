Firmware 1.2.2: level on GPIO6, tank and sensor settings on the setup page

Firmware 1.2.2 for the ESP32-S3-N16R8 borewell controller. Compiled with 0 warnings; not yet run on hardware.

- Tank level read on the ESP32's own ADC, GPIO6 (no ADS1115). Default shunt 120 ohm: 4 mA = 0.48 V, 20 mA = 2.40 V. Sensor fault below 3.8 mA or above 20.5 mA.
- Setup page: new "Tank and level transmitter" section (tank depth, transmitter range, shunt) and "Motor current" section (sensors fitted: none / 1 / 3, full-scale amps, volts at pin at full scale, motor running current, dry-run %). Saved in NVS, checked for range; shows the live level and current.
- Dry-run limit = running current x dry-run %. Start check = 20 % of running current.
- Retained config message reports the values under "hw".

Files: BorewellController-1.2.2.bin for OTA. BorewellController-1.2.2-full-flash.bin for a first USB flash at 0x0.
Same partition table as 1.2.1, so boards on 1.2.x can update by OTA.
