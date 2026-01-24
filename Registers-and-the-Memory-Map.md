# PART 3: Registers and the Memory Map

We've already taken a look at the registers and the memory map in P1. Here, we'll see a different perspective. To control a microcontroller at the bare-metal level, you must interact with registers—special memory addresses that directly control hardware behavior. Understanding the memory map of your microcontroller is what lets you blink an LED, configure a timer, or read from a sensor.

---
## Again, What Is a Register?

A register is a fixed-size (usually 8-, 16-, or 32-bit) chunk of memory mapped to a hardware peripheral.

- Writing to or reading from a register changes how the microcontroller behaves.
- **Example:** Writing `1` to a GPIO output register turns a pin high. Reading from an ADC result register gives you the last analog value.

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/a07c61db-e265-4347-95b1-242da8889ce3" />

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/5c2280cd-2772-4444-996b-371fb6c15690" />

---
## What Is the Memory Map?

Each peripheral and memory region (Flash, SRAM, GPIO, etc.) lives at a fixed address. This layout is called the memory map.

<img width="1015" height="1330" alt="image" src="https://github.com/user-attachments/assets/61caf5ad-1275-4f50-9262-73e4b932fba9" />

---

## How Registers Control Peripherals

Each peripheral is controlled by one or more registers. You read/write to these to configure behaviour.

**Example: Controlling a GPIO pin**

```
#define GPIO_MODER (_(volatile unsigned int_)0x48000000)  
#define GPIO_ODR (_(volatile unsigned int_)0x48000014)

int main(void) {  
GPIO_MODER |= (1 << (2 * 5)); // Set pin 5 to output mode  
GPIO_ODR |= (1 << 5); // Set pin 5 high  
}
```

### Register Structure Example

Let’s say we have a 32-bit register controlling a timer:

<img width="738" height="156" alt="image" src="https://github.com/user-attachments/assets/61fb071b-18b4-4a6f-8244-1964a7845170" />

<img width="753" height="163" alt="image" src="https://github.com/user-attachments/assets/d5e5721e-44eb-40a7-8a94-44c67902f8f5" />

| Bit(s) | Name      | Description                  |
| ------ | --------- | ---------------------------- |
| 0      | ENABLE    | Enable or disable the timer  |
| 1–3    | MODE      | Choose timer mode            |
| 4      | INTERRUPT | Enable interrupt on overflow |
| 8–15   | PRESCALER | Set speed of timer ticks     |

**To enable the timer:**

```
TIMER_CTRL |= (1 << 0); // Set ENABLE bit
```

**To set prescaler to 0x25:**

```
TIMER_CTRL &= ~(0xFF << 8); // Clear bits 8–15  
TIMER_CTRL |= (0x25 << 8); // Set bits 8–15 to 0x25
```

---

## Pin Multiplexing & Alternate Functions

Most microcontroller pins are multi-function. A single pin can be used for:
- Digital I/O
- UART transmit
- SPI clock
- ADC input
- etc.

Which function is active depends on:
- The peripheral clock (is it enabled?)
- The pin mode registers
- The alternate function selection registers

---

**Example: Selecting a UART TX pin**

Let’s say Pin A2 can be either GPIO or UART_TX.

**Steps to configure it as UART TX:**
1. Set the mode to Alternate Function
2. Select the correct AF number in the AFR register
3. Enable the UART peripheral clock
4. Set UART baud rate, enable UART

### Internal Peripherals You'll Commonly Configure

| Peripheral   | Purpose                                      |
|--------------|----------------------------------------------|
| GPIO         | Digital input/output                         |
| USART/UART   | Serial communication                         |
| SPI/I2C      | Communicate with other chips                 |
| TIMERS       | Delay generation, PWM, capture events        |
| ADC/DAC      | Analog input/output                          |
| NVIC         | Interrupt controller                         |
| SysTick      | System timer for delays                      |
| RCC          | Reset and clock control                      |
| SCB          | System Control Block (for exceptions, faults)|

### Where to Find All This?

- The reference manual tells you how registers behave.  
- The datasheet tells you what features the chip has and how pins are mapped.  

<img width="859" height="449" alt="image" src="https://github.com/user-attachments/assets/056b64a5-4fa0-414b-bf36-55b921b34373" />

---
### Summary

| Concept                    | Description                                 |
|----------------------------|---------------------------------------------|
| Register                   | A memory-mapped control unit                |
| Memory Map                 | Layout of memory and peripherals            |
| Peripheral                 | Hardware blocks controlled by registers     |
| Pin Multiplexing           | One pin, many possible roles                |
| Datasheet vs Reference Manual | Hardware features vs Register-level detail |

We’ll soon learn how to navigate datasheets and interpret the register maps with confidence.

---