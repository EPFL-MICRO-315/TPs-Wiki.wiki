# Introduction
- the STM32F4 is a 32-bit microcontroller series from STMicroelectronics including a standard ARM Cortex-M4 processor core, SRAM and flash memory and various peripherals

# Bus architecture
- The STM32F4 main system consists of a 32bit AHB bus matrix which connects the ARM processor to Flash memory, SRAM memory and peripheral buses APB1 and APB2.
- The picture below shows the bus matrix connections in more detail [STM32 Reference Manual chapter 2 **Memory and bus architecture**]
<p float="left">
  <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/stm32/stm32f4_bus_matrix.png" alt="drawing" width="900"/>
</p>

- The different buses are transparently mapped into the memory address space
- For example FLASH starts at 0x08000000, SRAM memory starts at 0x20000000 and peripheral buses AHBx and APBx start at 0x4000000
- At the address 0x00000000 is the interrupt vector table which is mapped either to SRAM or FLASH depending on the boot configuration
> REMOVE
- After reset, the peripheral clocks are disabled. First, we have to configure the clock and then enable the clock corresponding to the peripheral we would like to configure.
> END REMOVE

# Bitwise operations
- Reminder on bit manipulation in C
### Principal Logic Operator
- `&`: Perform a bitwise (bit by bit) logic **AND** operation between two values, e.g:
  ```c
  uint8_t out = (0b11110000 & 0b00111100); //out = 0b00110000
  ```
- `|`: Perform a bitwise (bit by bit) logic **OR** operation between two values, e.g:
  ```c
  uint8_t out = (0b11110000 | 0b00111100); //out = 0b11111100
  ```
- `^`: Perform a bitwise (bit by bit) logic **XOR** operation between two values, e.g:
  ```c
  uint8_t out = (0b11110000 ^ 0b00111100); //out = 0b11001100
  ```
- `<<`: Perform a **left shift** on a value (shift every to the left x times), e.g:
  ```c
  uint8_t out = (0b00111100 << 3); //out = 0b11100000
  ```
- `>>`: Perform a **right shift** on a value (shift every to the right x times), e.g:
  ```c
  uint8_t out = (0b00111100 >> 3); //out = 0b00000111
  ```
- `~`: Perform a **NOT** operation on a value (switch 0 and 1), e.g:
  ```c
  uint8_t out = ~0b10100110; //out = 0b01011001
  ```

### Common case of logic operations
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
  ```code
  uint8_t r |= (101 << 3); //r = 0bxx1x1xxx
  ```

# Clock configuration
- In the ST library, there is a file called **system_clock_config.c** which contains the function **SystemClock_Config**, the first function to be called
    - have a look at the main function in the file demo/main.c under the ST library
- The function will not be described in details, however, you can read the comments to have an overview of how the clock is configured
```c
/**
  * @brief  System Clock Configuration
  *         The system Clock is configured as follow :
  *            System Clock source            = PLL (HSE)
  *            SYSCLK(Hz)                     = 168000000
  *            HCLK(Hz)                       = 168000000
  *            AHB Prescaler                  = 1
  *            APB1 Prescaler                 = 4
  *            APB2 Prescaler                 = 2
  *            HSE Frequency(Hz)              = 24000000
  *            PLL_M                          = 24
  *            PLL_N                          = 336
  *            PLL_P                          = 2
  *            VDD(V)                         = 3.0
  *            Main regulator output voltage  = Scale1 mode
  *            Flash Latency(WS)              = 5
  * @param  None
  * @retval None
  */
```
- The system clock is set to 168 MHz and there is a prescaler of 4 configured for the APB1 bus peripheral that will be used further to configure the timer.
- ⚠ After the call of **SystemClock_Config**, you must enable the corresponding clock to use a peripheral (e.g: GPIO)
  - Set the **enable** bit in the registers **RCC_AHBxENR** or **RCC_APBxENR**y, depending on which bus the peripheral is connected to.
  - ex of demo/main.c under the ST library:
    ```c
    int main(void) {
      SystemClock_Config();
      RCC->AHB1ENR |= RCC_AHB1ENR_GPIODEN;
    }
    ```
# GPIO configuration