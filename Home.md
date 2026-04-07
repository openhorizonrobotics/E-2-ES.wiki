> **Use the bar on the right (PC) or at the bottom (Mobile) to navigate through the modules.**

---

## Course Structure

| Module | Topic                                                            |
| ------ | ---------------------------------------------------------------- |
| 1      | **Thinking Like an Embedded Engineer** (MCUs, memory, registers) |
| 2      | **Talking to Hardware** (GPIOs, registers, bitfields)            |
| 3      | **Debugging When It All Breaks**                                 |
| 4      | **Memory Matters** (RAM, Flash, stack, heap)                     |
| 5      | **Writing Your Own Drivers**                                     |
| 6      | **Project: Solve a Real Problem**                                |
| 7      | **Engineering Best Practices**                                   |
| 8      | **Intro to PCB Design**                                          |
| 9      | **Intro to Embedded OS Concepts**                                |

---

## Recommended Hardware (Besides Jumper Wires and Breadboards):
- [STM32F407 Discovery Board:](https://evelta.com/stm32f407g-disc1-stm32f4-discovery-kit/?sku=033-STM32F407G-DISC1&utm_source=google&utm_campaign=20308067004&utm_medium=cpc&utm_content=&utm_term=&gad_source=1&gad_campaignid=20317564702&gbraid=0AAAAADwtsXmUXBzsvNxrau34g9ijXG7Nr&gclid=CjwKCAjwhLPOBhBiEiwA8_wJHLBXfXzJOojTUMABEiwSu3aAIBxEk16IQoVwlo4gE7hvPQwplXyewRoC04MQAvD_BwE)
The STM32F407 Discovery is the primary development board used throughout this content. It is built around the STM32F407VGT6 microcontroller, a 32-bit ARM Cortex-M4 running at up to 168MHz with 1MB of Flash and 192KB of SRAM. The board includes an onboard ST-LINK programmer, a MEMS microphone, an accelerometer, audio DAC, and four user LEDs, making it self-contained enough for most experiments without additional hardware. It is a strong learning platform because its reference manual and datasheet are exhaustive, its peripheral set covers every interface you will encounter in robotics, and the STM32 ecosystem is one of the most widely used in professional embedded development.

- [Logic Analyzer](https://robu.in/product/usb-logic-analyze-24m-8ch-mcu-arm-fpga-dsp-debug-tool/?gad_source=1&gad_campaignid=21296336107&gbraid=0AAAAADvLFWcAnK9chHTaeEbjk8zjamIeq&gclid=CjwKCAjwhLPOBhBiEiwA8_wJHH6i_dXfl4GuNFU5s9uZzr1V6yk9yJ9PAtCWfL10wkLF1v6KFU5BIBoCh6kQAvD_BwE)
- [MPU6050 Inertial Sensor](https://robu.in/product/mpu6500-gyroscope-accelerometer-digital-motion-processor-dmp-6-axis-motion-sensor-with-i2c-spi-interface/?gad_source=1&gad_campaignid=20363337560&gbraid=0AAAAADvLFWcrqCkm8FROY6m7UZo9NaTP0&gclid=CjwKCAjwhLPOBhBiEiwA8_wJHPHd1QpSxna7qjD9VUEpYOO2MRIj4lJUk6IR1U456ks73IfUSziIPBoCPqsQAvD_BwE)
- [STM32 Blue Pill](https://robu.in/product/stm32f103c8t6-minimum-system-board-microcomputer-stm32-arm-core-board/?gad_source=1&gad_campaignid=21296336107&gbraid=0AAAAADvLFWcAnK9chHTaeEbjk8zjamIeq&gclid=CjwKCAjwhLPOBhBiEiwA8_wJHNI351Y-JizckilKUfwgFeLkN-ghwhqwvWJwLOMJntyOA2TwMk4sIBoCt0YQAvD_BwE)
- [ST-Link Programmer](https://robu.in/product/st-link-v2-programmer-for-stm8-and-stm32/?gad_source=1&gad_campaignid=21296336107&gbraid=0AAAAADvLFWcAnK9chHTaeEbjk8zjamIeq&gclid=CjwKCAjwhLPOBhBiEiwA8_wJHGoE1ryUpH66jB8aeflqz8X2X_o2TFiN0qvUnQALItsabcv8z-FAcRoCHFsQAvD_BwE)
- [USB-UART Bridge](https://robu.in/product/ft232rl-usb-to-ttl-5v-3-3v-download-cable-to-serial-adapter-module-for-arduino/?gad_source=1&gad_campaignid=21296336107&gbraid=0AAAAADvLFWcAnK9chHTaeEbjk8zjamIeq&gclid=CjwKCAjwhLPOBhBiEiwA8_wJHOxNQMgRq-bQDaODhnWc84OrQj0QN132m78EV6JSW2L5YbKSwpOlmxoCVvEQAvD_BwE)
- [USB Mini Cable](https://robu.in/product/cable-arduino-nano-usb-2-0-usb-2-0-mini-b-20cm/?gad_source=1&gad_campaignid=17427802559&gbraid=0AAAAADvLFWf6Epvx5S0BiuYcgUnvtksvU&gclid=CjwKCAjwhLPOBhBiEiwA8_wJHGIrna9zBozW1BAUpKiUVFn3uQip4JeYFFz_vk2Ko0VaBBG_mvh3axoCcZkQAvD_BwE)
- [Potentiometers](https://robu.in/product/100k-ohm-3pin-15mm-shaft-potentiometer-pack-of-3/?gad_source=1&gad_campaignid=17427802703&gbraid=0AAAAADvLFWdUUivArWAqyXnp8YO0lzXeE&gclid=CjwKCAjwhLPOBhBiEiwA8_wJHIoGN8EPmmWB9tbnJzx7BYz2HWLSxtz3vhXrCSA5qGmZnqrlEXnF0xoCLeIQAvD_BwE)
- [A4988 Stepper Driver](https://robu.in/product/a4988-driver-stepper-motor-driver/?gad_source=1&gad_campaignid=21296336107&gbraid=0AAAAADvLFWcAnK9chHTaeEbjk8zjamIeq&gclid=CjwKCAjwhLPOBhBiEiwA8_wJHNIv97o521Dylusz9cV-MlPa9ITEGlj3qKddvsISHdAffFTRXvCf1BoCkXIQAvD_BwE)
- [PCA9685 Servo Distribution Board](https://robu.in/product/16-channel-12-bit-pwmservo-driver-i2c-interface-pca9685-arduino-raspberry-pi/?gad_source=1&gad_campaignid=21296336107&gbraid=0AAAAADvLFWcAnK9chHTaeEbjk8zjamIeq&gclid=CjwKCAjwhLPOBhBiEiwA8_wJHGqr8xBgVSYF5Q9LE2v45G5OJqhRFnO4sfiZ65CcfFWBowa4NLGyCBoCQawQAvD_BwE)
- [VL53L1X Time of Flight](https://robokits.co.in/sensors/lidar-laser-rangefinders/vl53l1x-laser-time-of-flight-tof-4-meters-ranging-sensor-module-i2c-interface?srsltid=AfmBOoq_kjAbEAiyawCNdivaSv-2uCYGKLhqXiN-z1mwXMBBZFxk11VT&)
- [BME280](https://robu.in/product/gy-bme280-5v-temperature-and-humidity-sensor/?gad_source=1&gad_campaignid=20363337560&gbraid=0AAAAADvLFWcrqCkm8FROY6m7UZo9NaTP0&gclid=CjwKCAjwhLPOBhBiEiwA8_wJHAFSPhJvyZLLHBp1sQ1JwzDGFKvRWtPVNbuwJ64bkhkp2LH8qsyJtBoCFo8QAvD_BwE)

--- 