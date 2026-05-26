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

In this section, I'll take you through all the devices, sensors, modules and utilities that I've used throughout this couse. I've attempted to provide country-agnostic links, but keep in mind that you're welcome to obtain these devices from any platform of your choice. Don't get too hung up on the distributor brand either; it makes no difference when a sensor is either from Sparkfun or Adafruit.  

## Recommended Hardware (Besides Jumper Wires and Breadboards):
- [STM32F407 Discovery Board](https://estore.st.com/en/stm32f407g-disc1-cpn.html?srsltid=AfmBOoo9B556NLc07-FfyoJPS6nfy-9fBNsR5Qfsck8yn7v2qzoIwraNErA) | Usage: Throughout all the modules.

The STM32F407 Discovery is the primary development board used throughout this content, built around the STM32F407VGT6 -- a 32-bit ARM Cortex-M4 running at up to 168MHz with 1MB of Flash and 192KB of SRAM. The board includes an onboard ST-LINK programmer, four user LEDs, and a broad peripheral set covering every interface you will encounter in robotics. It is a strong learning platform because its reference manual and datasheet are exhaustive, and the STM32 ecosystem is one of the most widely used in professional embedded development.

_- Alternative Development Board in Place of STM32 Discovery: [STM32 Nucleo F446RE](https://www.st.com/en/evaluation-tools/nucleo-f446re.html)_

_While the projects in this course are written for the STM32F4 Discovery, you can use the STM32 Nucleo F446RE as a substitute with minor project modifications in STM32CubeIDE. The Morpho and Arduino headers make the Nucleo easier to integrate into breadboards and custom circuits than the Discovery’s bulky, dual-row male headers._ 


- [Logic Analyzer](https://www.amazon.in/Logic-8-Channels-sampling-frequency-development/dp/B0F3P8668B?source=ps-sl-shoppingads-lpcontext&ref_=fplfs&psc=1&smid=A3UEDRBHLUOSZB) | Usage: Basic utility, it is used throughout many of the modules.

A logic analyzer captures and displays digital signals in real time, making it indispensable when writing drivers for communication protocols like I2C, SPI, and UART. It lets you see exactly what your code is transmitting at the wire level -- confirming register addresses, checking byte order, and catching protocol violations that are invisible in a debugger. A low-cost 8-channel USB logic analyzer compatible with the open-source PulseView software is sufficient for all experiments in this content. The Saleae Logic Pro is a professional alternative with better signal integrity and analog capture support, at a significantly higher price.

_Note: You may use any functional logic analyzer you find. Most clones work well with Salae Logic 2.0; that's the program we'll use for signal analysis._


- [MPU6050 Inertial Sensor](https://www.amazon.in/Electronic-Spices-MPU6050-Gyroscope-Accelerometer/dp/B0BHWDMBBB) | Usage: [Chapter 2.6](https://github.com/openhorizonrobotics/E-2-ES/wiki/06.-Experiments-With-Peripherals), [Chapter 5.2](https://github.com/openhorizonrobotics/E-2-ES/wiki/02.-Writing-a-Driver-for-the-MPU6050-IMU)

The MPU6050 is a 6-axis IMU combining a 3-axis gyroscope and accelerometer in a single I2C package, and one of the most widely used sensors in robotics education. It is an excellent driver-writing target because its register map is dense, it requires multi-byte burst reads, and its onboard FIFO buffer introduces non-trivial read logic. Breakout boards are widely available and inexpensive. The MPU9250 is a drop-in successor that adds a 3-axis magnetometer for full 9-axis sensing.


- [STM32 Blue Pill](https://www.google.com/search?q=STM32F103C8T6+Development+Board&prds=catalogid%3A6037735776509802364%2CheadlineOfferDocid%3A508119732785781255%2Cproductid%3A1448905984503751977%2Cpvo%3A38%2Cpvt%3Ahg&ibp=oshop&gemcid=c_2687afd5a311ae99&gemrid=r_169a16ee5c5269a6&pvo=38&opi=103135050&gl=IN&hl=en&noiga=1) | Usage: [Chapter 2.6](https://github.com/openhorizonrobotics/E-2-ES/wiki/06.-Experiments-With-Peripherals), [Chapter 2.7](https://github.com/openhorizonrobotics/E-2-ES/wiki/07.-Blue-Pill-Flash-Guide)

The Blue Pill is a minimal low-cost board built around the STM32F103C8T6 -- a Cortex-M3 running at 72MHz with 64KB of Flash and 20KB of SRAM. It has no onboard programmer and requires an external ST-LINK or USB-UART adapter to flash. Its severe resource constraints make it a useful companion device for demonstrating why memory efficiency matters -- code that runs comfortably on the F407 may need significant optimisation to fit on the F103. The Black Pill, based on the STM32F401 or STM32F411, is a direct upgrade with a Cortex-M4 and more Flash and SRAM.

Note: It is not imperative to use the "Blue Pill". If you happen to possess any other microcontroller like the Arduino or the Nucleo, you can easily set up those devices to receive comms from the master board.  

- [ST-Link Programmer](https://www.google.com/search?q=ST-Link+V2+Programmer&prds=catalogid%3A12928646703727979367%2Cgpcid%3A2986328031148280777%2CheadlineOfferDocid%3A11352556140282926762%2Cmid%3A576462886926637955%2Cproductid%3A324418459092096658%2Cpvo%3A38%2Cpvt%3Ahg&ibp=oshop&gemcid=c_2687afd5a311ae99&gemrid=r_169a16ee5c5269a6&pvo=38&opi=103135050&gl=IN&hl=en&noiga=1) | Usage: [Chapter 2.6](https://github.com/openhorizonrobotics/E-2-ES/wiki/06.-Experiments-With-Peripherals), [Chapter 2.7](https://github.com/openhorizonrobotics/E-2-ES/wiki/07.-Blue-Pill-Flash-Guide)

The ST-LINK is ST Microelectronics' debug and programming adapter for STM32 microcontrollers, connecting to the target via a 4-pin SWD interface and to your computer via USB. It is the tool STM32CubeIDE uses to flash firmware and run debug sessions. The STM32F407 Discovery has an onboard ST-LINK, so a standalone unit is only needed for boards that do not, such as the Blue Pill. Inexpensive ST-LINK V2 clones are widely available and work reliably for all experiments in this content.

Note: 
> - This programmer is only required if you get a "Blue Pill". More importantly, I don't recommend buying the manufacturer spec STLink -- It costs 30-40 USD and won't carry much utility. Instead, get the clone.
> - That said, there is a minor inconvenience we'll have to overcome if we use the clone. Most of these won't work with the STM32CubeIDE for flasing our project binary. Instead, we'll have to use an open source tool for flasing our blue-pill. A [tutorial](https://github.com/openhorizonrobotics/E-2-ES/wiki/07.-Blue-Pill-Flash-Guide) covering this subject is present in Module 2. 


- [USB-UART Bridge](https://robu.in/product/ft232rl-usb-to-ttl-5v-3-3v-download-cable-to-serial-adapter-module-for-arduino/?gad_source=1&gad_campaignid=21296336107&gbraid=0AAAAADvLFWcAnK9chHTaeEbjk8zjamIeq&gclid=CjwKCAjwhLPOBhBiEiwA8_wJHOxNQMgRq-bQDaODhnWc84OrQj0QN132m78EV6JSW2L5YbKSwpOlmxoCVvEQAvD_BwE) | Usage: Basic utility, it is used throughout many of the modules.

A USB-UART bridge converts between USB on your computer and a TTL-level UART on your microcontroller, providing a simple serial connection for printf output. It is used throughout this content to receive UART output from the STM32's USART2 peripheral on pins PA2 and PA3. The CP2102 and CH340G are the most common chips used in these adapters and both work well at 115200 baud. Ensure the adapter supports 3.3V logic levels -- the STM32F4's GPIO pins are 3.3V and a 5V adapter connected directly risks damaging the MCU.


- [USB Mini Cable](https://robu.in/product/cable-arduino-nano-usb-2-0-usb-2-0-mini-b-20cm/?gad_source=1&gad_campaignid=17427802559&gbraid=0AAAAADvLFWf6Epvx5S0BiuYcgUnvtksvU&gclid=CjwKCAjwhLPOBhBiEiwA8_wJHGIrna9zBozW1BAUpKiUVFn3uQip4JeYFFz_vk2Ko0VaBBG_mvh3axoCcZkQAvD_BwE) | Usage: Basic utility. You Cannot skip this.

The USB Mini-B cable connects the STM32F407 Discovery board to your computer for power and ST-LINK communication. Not all USB Mini cables are equal -- cables sold as charge-only lack the data lines and will power the board but will not be recognised by STM32CubeIDE. Always use a data-capable cable and verify the product listing explicitly states data transfer support before purchasing.


- [Potentiometers](https://robu.in/product/100k-ohm-3pin-15mm-shaft-potentiometer-pack-of-3/?gad_source=1&gad_campaignid=17427802703&gbraid=0AAAAADvLFWdUUivArWAqyXnp8YO0lzXeE&gclid=CjwKCAjwhLPOBhBiEiwA8_wJHIoGN8EPmmWB9tbnJzx7BYz2HWLSxtz3vhXrCSA5qGmZnqrlEXnF0xoCLeIQAvD_BwE) | Usage: [Chapter 2.6](https://github.com/openhorizonrobotics/E-2-ES/wiki/06.-Experiments-With-Peripherals)

Potentiometers are variable resistors that produce an analog voltage proportional to their physical position, making them one of the simplest inputs for ADC experiments. They are used here to generate a continuously varying analog signal for testing ADC configuration and DMA transfers -- skills directly applicable to reading analog sensors in robotics. Standard 10K ohm through-hole potentiometers are suitable and widely available. A resistive joystick module is a more application-relevant alternative, providing two potentiometers on orthogonal axes.


- [A4988 Stepper Driver](https://robu.in/product/a4988-driver-stepper-motor-driver/?gad_source=1&gad_campaignid=21296336107&gbraid=0AAAAADvLFWcAnK9chHTaeEbjk8zjamIeq&gclid=CjwKCAjwhLPOBhBiEiwA8_wJHNIv97o521Dylusz9cV-MlPa9ITEGlj3qKddvsISHdAffFTRXvCf1BoCkXIQAvD_BwE) | Usage: [Chapter 5.3](https://github.com/openhorizonrobotics/E-2-ES/wiki/03.-Writing-a-Driver-for-the-A4988-Stepper-Motor-Driver)

The A4988 is a microstepping bipolar stepper motor driver that exposes a simple step-and-direction interface to the microcontroller, with current control and microstepping logic handled entirely by the chip. It is used here to demonstrate hardware timer-driven pulse generation and GPIO-controlled microstepping, and appears in most desktop 3D printers and small CNC machines. The DRV8825 is a common alternative with higher current capacity and 32-step microstepping. The TMC2208 is a more advanced option adding UART configuration and smoother motion, used in quieter 3D printers.


- [PCA9685 Servo Distribution Board](https://robu.in/product/16-channel-12-bit-pwmservo-driver-i2c-interface-pca9685-arduino-raspberry-pi/?gad_source=1&gad_campaignid=21296336107&gbraid=0AAAAADvLFWcAnK9chHTaeEbjk8zjamIeq&gclid=CjwKCAjwhLPOBhBiEiwA8_wJHGqr8xBgVSYF5Q9LE2v45G5OJqhRFnO4sfiZ65CcfFWBowa4NLGyCBoCQawQAvD_BwE) | Usage: [Chapter 5.4](https://github.com/openhorizonrobotics/E-2-ES/wiki/04.-Writing-a-Driver-for-the-PCA9685-PWM-Distribution-Board)

The PCA9685 is a 16-channel 12-bit PWM controller that communicates over I2C, designed for driving servos from a microcontroller with limited hardware PWM channels. Writing a driver for it requires understanding prescaler calculation, the ON/OFF tick register model, and angle-to-register value translation. It appears throughout robotics in servo arrays, hexapod leg controllers, and pan-tilt camera mounts. For single or dual channel servo work the STM32's onboard hardware timers can drive PWM directly without any external IC.


- [VL53L1X Time of Flight](https://robokits.co.in/sensors/lidar-laser-rangefinders/vl53l1x-laser-time-of-flight-tof-4-meters-ranging-sensor-module-i2c-interface?srsltid=AfmBOoq_kjAbEAiyawCNdivaSv-2uCYGKLhqXiN-z1mwXMBBZFxk11VT&) | Usage: [Chapter 5.6](https://github.com/openhorizonrobotics/E-2-ES/wiki/06.-Integrating-the-VL53L1X-Using-ST%27s-ULD-API)

The VL53L1X is a laser-ranging sensor from ST Microelectronics that measures distance by timing the return of an infrared laser pulse, capable of ranging up to 4 metres with millimetre resolution over I2C. It is far more capable than ultrasonic alternatives -- faster, more accurate, and effective on surfaces that confuse ultrasonic sensors. Writing a driver is a valuable exercise in datasheet discipline as the initialisation sequence involves writing approximately 100 registers in a specific order. The VL53L0X is an older shorter-range predecessor with a simpler initialisation sequence if a less demanding alternative is needed.


- [BME280](https://robu.in/product/gy-bme280-5v-temperature-and-humidity-sensor/?gad_source=1&gad_campaignid=20363337560&gbraid=0AAAAADvLFWcrqCkm8FROY6m7UZo9NaTP0&gclid=CjwKCAjwhLPOBhBiEiwA8_wJHAFSPhJvyZLLHBp1sQ1JwzDGFKvRWtPVNbuwJ64bkhkp2LH8qsyJtBoCFo8QAvD_BwE) | Usage: [Chapter 5.5](https://github.com/openhorizonrobotics/E-2-ES/wiki/05.-Writing-a-Driver-for-the-BME280-Environmental-Sensor)

The BME280 is a combined pressure, temperature, and humidity sensor from Bosch that supports both I2C and SPI, making it one of the few sensors here that demonstrates both interfaces. Raw ADC values must be corrected using factory-calibrated compensation coefficients stored in the device's non-volatile memory, making the compensation algorithm an excellent exercise in translating a datasheet specification into C code. The BMP280 is a pressure and temperature only variant at a lower cost. The BME680 extends the feature set with a gas resistance sensor for air quality measurement.


--- 

## Recommended Software

- [STM32CubeIDE:](https://www.st.com/en/development-tools/stm32cubeide.html)
STM32CubeIDE is an all-in-one development tool from STMicroelectronics designed specifically for STM32 microcontrollers. It integrates peripheral configuration, code generation, and compilation into a single environment based on the Eclipse framework. By utilizing the built-in STM32CubeMX functionality, developers can visually map out pinouts and clock trees before diving into C/C++ coding and advanced debugging.

- [CuteCom:](https://cutecom.sourceforge.net/)
CuteCom is a lightweight, open-source graphical serial terminal used to communicate with hardware devices via RS232 or USB-to-serial adapters. Unlike command-line tools, it provides a user-friendly interface for sending and receiving data, managing baud rates, and logging sessions to files. It is particularly popular in Linux environments for its simplicity and the "input history" feature that allows for quick repetitive testing.

- [Saleae Logic:](https://www.saleae.com/downloads)
Saleae Logic is a high-performance logic analyzer and software suite used to capture, record, and decode digital signals from electronic circuits. It allows engineers to "see" the electrical transitions of protocols like SPI, I2C, and UART in real-time to troubleshoot timing issues or data corruption. The software is highly regarded for its intuitive, fluid interface that makes navigating massive amounts of captured data effortless.

---