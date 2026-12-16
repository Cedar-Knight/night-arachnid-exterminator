# Night Arachnid Exterminator

Arduino firmware for a four-legged robot built around an ESP8266 and eight servos.
The controller exposes commands over a local Wi-Fi access point and plays
predefined servo motion sequences for standing, walking and turning.

## Source

[ap4z/ap4z.ino](ap4z/ap4z.ino) is the controller sketch. For local hardware use,
replace the sample Wi-Fi placeholders with a unique test-network name and password.
Do not commit actual credentials. Use the ESP8266 board profile and dependencies
for your hardware; the sketch references ESP8266WiFi, Servo, and dummy.h.

This repository does not bundle device drivers, installers, or compiled firmware.
The published source is a documentation snapshot, not a new hardware validation.
