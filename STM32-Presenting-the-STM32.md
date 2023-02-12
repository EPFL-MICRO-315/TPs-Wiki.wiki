# Introduction
- The STM32F4 is a 32-bit microcontroller series from STMicroelectronics including a standard ARM Cortex-M4 processor core, SRAM and flash memory and various peripherals
- More information:
  - [STM32F407 Data Sheet](https://github.com/EPFL-MICRO-315/TPs-Student/wiki/datasheets/STM32-datasheet.pdf)
  - [STM32F407 Reference Manual](https://github.com/EPFL-MICRO-315/TPs-Student/wiki/datasheets/STM32-reference-manual.pdf)
  - [Cortex-M4 Technical Reference Manual](https://github.com/EPFL-MICRO-315/TPs-Student/wiki/datasheets/Cortex-M4-technical-reference-manual.pdf)
  - [Cortex-M4 Generic User Guide](https://github.com/EPFL-MICRO-315/TPs-Student/wiki/datasheets/Cortex-M4-generic-user-guide.pdf)

# Bus architecture
- The STM32F4 main system consists of a 32bit AHB bus matrix which connects the ARM processor to Flash memory, SRAM memory and peripheral buses APB1 and APB2
- The picture below shows the bus matrix connections in more detail [STM32 Reference Manual chapter 2 **Memory and bus architecture**]
  <p float="left">
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/stm32/stm32f4_bus_matrix.png" alt="drawing" width="900"/>
  </p>
- The different buses are transparently mapped into the memory address space
- For example FLASH starts at 0x08000000, SRAM memory starts at 0x20000000 and peripheral buses AHBx and APBx start at 0x4000000
- At the address 0x00000000 is the interrupt vector table which is mapped either to SRAM or FLASH depending on the boot configuration
- `REMOVE?`After reset, the peripheral clocks are disabled. First, we have to configure the clock and then enable the clock corresponding to the peripheral we would like to configure

# Bitwise operations
- Reminder on bit manipulation in C
### Principal Logic Operator
- `&`: Perform a bitwise (bit by bit) logical **AND** operation between two values, e.g:
  ```c
  uint8_t out = (0b11110000 & 0b00111100); //out = 0b00110000
  ```
- `|`: Perform a bitwise (bit by bit) logical **OR** operation between two values, e.g:
  ```c
  uint8_t out = (0b11110000 | 0b00111100); //out = 0b11111100
  ```
- `^`: Perform a bitwise (bit by bit) logical **XOR** operation between two values, e.g:
  ```c
  uint8_t out = (0b11110000 ^ 0b00111100); //out = 0b11001100
  ```
- `<<`: Perform a **left shift** on a value (shift every bit to the left x times), e.g:
  ```c
  uint8_t out = (0b00111100 << 3); //out = 0b11100000
  ```
- `>>`: Perform a **right shift** on a value (shift every bit to the right x times), e.g:
  ```c
  uint8_t out = (0b00111100 >> 3); //out = 0b00000111
  ```
- `~`: Perform a **NOT** operation on a value (switch 0 and 1), e.g:
  ```c
  uint8_t out = ~0b10100110; //out = 0b01011001
  ```

### Common case of logical operations
- Clear (set bit to 0) the n'th bit from the right in the `r` register, won't affect other bits:
  ```c
  uint8_t r &= ~(1 << n);
  ```
- Set(set bit to 1) the n'th bit from the right in the `r` register, won't affect other bits:
  ```c
  uint8_t r |= (1 << n);
  ```
- Clear a set of bits in the `r` register:
  ```c
  uint8_t r = r & ~0b11001110; //r = 0bxx00xxx0
  uint8_t r &= ~0b11001110; //same as above
  ```
- Insert a set of bits in the `register` at the third position from the right
  ```c
  uint8_t r |= (101 << 3); //r = 0bxx1x1xxx
  ```
