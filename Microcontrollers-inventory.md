* stm32f103 bluepill - cortex-m3, usb
  * gcc, rust supported
* stellaris launchpad lm4f120xl - dev board
  * openocd (`-f ek-lm4f232`)
  * gcc, rust
* arm-link ob v4.3 (segger jlink clone)
  * openocd (`-f interface/jlink.cfg -c "transport select swd"`)
* ATMEGA32U4 Mini BS Micro
  * arduino leonardo compatible
  * `import serial; ser = serial.Serial('/dev/ttyACM0', 1200); ser.setDTR(0); ser.close()`
  * `avrdude -patmega32u4 -cavr109 -v -P/dev/ttyACM0 -b57600`
* atmel attiny817-xmini - dev board
  * avrdude 6.4 required (`-c xplainedmini_updi -p t817`)
* WiPy 2.0 esp32
* Buspirate 4.0 (PIC24FJ256GB106)
* nrf52832 bluefruit feather - cortex-m4, batt charger, usb - not tested
* nrf52832 holyiot [YJ-16032](http://www.holyiot.com/tp/2019042810003248032.pdf) ibeacon - not tested
* ulx3s fpga+esp32 https://radiona.org/ulx3s/
* [STM32G0316-DISCO](https://www.st.com/content/st_com/en/products/evaluation-tools/product-evaluation-tools/mcu-mpu-eval-tools/stm32-mcu-mpu-eval-tools/stm32-discovery-kits/stm32g0316-disco.html)

references:
* https://github.com/gdamjan/arm-playground/
* https://github.com/TeXitoi/blue-pill-quickstart
* http://dangerousprototypes.com/docs/Bus_Pirate_v4_design_overview
* https://github.com/sudar/Arduino-Makefile/issues/30
* https://docs.pycom.io/datasheets/development/wipy2
* https://store.arduino.cc/arduino-micro
* https://github.com/classycodeoss/nrf52-ibeacon


intereseting projects:
* https://github.com/libopencm3/libopencm3
* https://github.com/blacksphere/blackmagic
* https://platformio.org/platformio-ide