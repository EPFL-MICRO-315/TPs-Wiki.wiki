# Introduction
- the STM32F4 is a 32-bit microcontroller series from STMicroelectronics including a standard ARM Cortex-M4 processor core, SRAM and flash memory and various peripherals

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
  ```c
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
- The system clock is set to 168 MHz and there is a prescaler of 4 configured for the APB1 bus peripheral that will be used further to configure the timer
- ⚠ After the call of **SystemClock_Config**, you must enable the corresponding clock to use a peripheral (e.g: GPIO)
  - Set the **enable** bit in the registers **RCC_AHBxENR** or **RCC_APBxENR**y, depending on which bus the peripheral is connected to
  - ex of demo/main.c under the ST library:
    ```c
    int main(void) {
      SystemClock_Config();
      RCC->AHB1ENR |= RCC_AHB1ENR_GPIODEN;
    }
    ```
# GPIO configuration
- In this example we configure pin 11 of port GPIOD, which is connected to LED7
- To be able to use the GPIOD peripheral we need to enable its clock
- All GPIOs are on the AHB1 bus
  - 💡 You can find this information in the Reference Manual or in the datasheet in chapter Memory map
- Here, we enable GPIOD clock by setting **GPIODEN** bit in the **AHB1ENR** register, which is shown in the figure below
  <p float="left">
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/stm32/stm32f4_RCC_AHB1ENR.png" alt="drawing" width="900"/>
  </p>
- The peripheral registers and bit masks are conveniently defined in **stm32f407xx.h** as shown in listing below
  ```c
  #define RCC_AHB1ENR_GPIODEN_Pos            (3U)
  #define RCC_AHB1ENR_GPIODEN_Msk            (0x1U << RCC_AHB1ENR_GPIODEN_Pos)   /*!< 0x00000008 */
  #define RCC_AHB1ENR_GPIODEN                RCC_AHB1ENR_GPIODEN_Msk
  ```
- Register access happens through C structures which are grouped by peripheral
- The **RCC** struct groups the *Reset and clock control* and contains the **AHB1EN**
  ```c
  typedef struct
  {
    __IO uint32_t CR;
    __IO uint32_t PLLCFGR;
    __IO uint32_t CFGR;
    __IO uint32_t CIR;
    __IO uint32_t AHB1RSTR;
    __IO uint32_t AHB2RSTR;
    __IO uint32_t AHB3RSTR;
    uint32_t      RESERVED0;
    __IO uint32_t APB1RSTR;
    __IO uint32_t APB2RSTR;
    uint32_t      RESERVED1[2];
    __IO uint32_t AHB1ENR;
    __IO uint32_t AHB2ENR;
    __IO uint32_t AHB3ENR;
    uint32_t      RESERVED2;
    __IO uint32_t APB1ENR;
    __IO uint32_t APB2ENR;
    uint32_t      RESERVED3[2];
    __IO uint32_t AHB1LPENR;
    __IO uint32_t AHB2LPENR;
    __IO uint32_t AHB3LPENR;
    uint32_t      RESERVED4;
    __IO uint32_t APB1LPENR;
    __IO uint32_t APB2LPENR;
    uint32_t      RESERVED5[2];
    __IO uint32_t BDCR;
    __IO uint32_t CSR;
    uint32_t      RESERVED6[2];
    __IO uint32_t SSCGR;
    __IO uint32_t PLLI2SCFGR;
  } RCC_TypeDef;
  #define RCC                 ((RCC_TypeDef *) RCC_BASE) //Here RCC_BASE is just an address
  ```
- Below is the code to enable the clock
  ```c
  // enable GPIOD clock
  RCC->AHB1ENR |= RCC_AHB1ENR_GPIODEN;
  ```

## GPIO Peripheral
- A General-purpose I/O (GPIO) port has up to 16 I/O pins which can be configured individually
- The figure below shows the basic GPIO structure for one port bit
- Study the schema to get an understanding of the peripheral functions
  <p float="left">
    <img src="https://github.com/EPFL-MICRO-315/TPs-Student/wiki/pictures/stm32/stm32f4_gpio.png" alt="drawing" width="900"/>
  </p>
- A GPIO pin has 4 configuration registers:
  - **MODER**: Mode configuration (input, output, alternate function or analog)
  - **OTYPER**: Output type (push-pull or open-drain)
  - **PUPDR**: pull type (pull-up, pull-down or floating)
  - **OSPEEDR**: output speed (4 levels)
- ⚠⚠ WARNING 1: If you configure the wrong GPIO as output you can damage the robot! So double check before running your code that the configurations are correctly done
- ⚠⚠ WARNING 2: Remove the battery while manipulating GPIOs to avoid damaging the stepper motors
- Go through chapter 8.4 *GPIO registers* on page 283 of the Reference Manual to find out which bits to set to configure a GPIO pin as open-drain output
- Below is the code to configure LED7 - GPIOD 11 as an open-drain output
  ```c
  // LED7 - GPIOD 11
  #define LED7_PORT	GPIOD
  #define LED7_PIN	11

  // Enable GPIOD peripheral clock
  RCC->AHB1ENR |= RCC_AHB1ENR_GPIODEN;

  // Output mode : MODERy = 01
  LED7_PORT->MODER = (LED7_PORT->MODER & ~(3 << (LED7_PIN * 2))) | (1 << (LED7_PIN * 2));
  // Output type open-drain : OTy = 1
  LED7_PORT->OTYPER |= (1 << LED7_PIN);
  // Output data low : ODRy = 0
  LED7_PORT->ODR &= ~(1 << LED7_PIN);
  // Floating, no pull-up/down : PUPDRy = 00
  LED7_PORT->PUPDR &= ~(3 << (LED7_PIN * 2));
  // Output highest speed : OSPEEDRy = 11
  LED7_PORT->OSPEEDR |= (3 << (LED7_PIN * 2));
  ```

## GPIO data access
- There are 3 registers to access the GPIO input and output data:
  - **GPIO->IDR** Input data register: allows reading GPIO input state and
  - **GPIO->ODR** Output data register: allows writing GPIO output state
  - **GPIO->BSRR** Bit set/reset register
- To change the output state of a pin you have to read the register value, apply a bit mask and write it back to the register
- ⚠ This can be problematic because between read and write an interrupt can occur and the same register might be accessed form the interrupt service routine
- In this case the change from the interrupt will be overwritten by the write back of the base program
- 💡 To address this problem there is a third 32bit register, the **BSRR**, which is write-only
- It allows setting and resetting **ODR** bits by one write access
- Writing a one to the upper 16 bits will reset the corresponding bit in **ODR** to 0, while writing a one to the lower 16 bits will set the corresponding bit to 1

# Timer configuration
- This section will cover the set up of a timer interruption (**TIM7** will be used as an example)
- A typical timer setup requires a start function to initialize the timer
  ```c
  void timer7_start(void)
  {
      // Enable TIM7 clock
      RCC->APB1ENR |= RCC_APB1ENR_TIM7EN;

      // Enable TIM7 interrupt vector
      NVIC_EnableIRQ(TIM7_IRQn);

      // Configure TIM7
      TIM7->PSC = PRESCALER - 1;      // Note: final timer clock  = timer clock / (prescaler + 1)
      TIM7->ARR = COUNTER_MAX - 1;    // Note: timer reload takes 1 cycle, thus -1
      TIM7->DIER |= TIM_DIER_UIE;     // Enable update interrupt
      TIM7->CR1 |= TIM_CR1_CEN;       // Enable timer
  }
  ```
  - ⚠ Before you can access the timer registers you have to enable the clock
    - **TIM7** is connected to **APB1** as it is shown for instance in the block diagram of the microcontroller in the datasheet
    - => you have to set the **TIM7EN** enable bit in **RCC->APB1ENR**
  - Every interrupt must be enabled in the *Nested vectored interrupt controller (NVIC)* in order to generate an interrupt
    - call the provided function **NVIC_EnableIRQ(TIM7_IRQn)** with the interrupt number as argument, in this case **TIM7_IRQn**
    - 💡 IRQ stands for Interrupt ReQuest
    - 💡 The interrupt number is defined in the enum **IRQn_Type** in the header file *stm32f407xx.h*
- Then you need to implement the interrupt service routine (ISR)
  ```c
  // Timer 7 Interrupt Service Routine
  void TIM7_IRQHandler(void)
  {
      /*
      *
      *   BEWARE !!
      *   Based on STM32F40x and STM32F41x Errata sheet - 2.1.13 Delay after an RCC peripheral clock enabling
      *
      *   As there can be a delay between the instruction of clearing of the IF (Interrupt Flag) of corresponding register (named here CR) and
      *   the effective peripheral IF clearing bit there is a risk to enter again in the interrupt if the clearing is done at the end of ISR.
      *
      *   As tested, only the workaround 3 is working well, then read back of CR must be done before leaving the ISR
      *
      */

      /* do something ... */

      // Clear interrupt flag
      TIM7->SR &= ~TIM_SR_UIF;
      TIM7->SR; // Read back in order to ensure the effective IF clearing
  }
  ```
  - 💡 The address of the interrupt routines is placed in the interrupt vector table, which is defined in the file *TP1_blinky/ST/startup_stm32f407xx.s*
  - 💡 Implementing the interrupt handler overwrites the default handler
  - 💡 The compiler knows this function is the interrupt handler of the timer 7 thanks to the file *startup_stm32f407xx.s*
- Now you can start configuring the TIM7 timer using the following registers:
  - **CR1**: Control Register 1, configure and enable the timer
  - **DIER**: DMA/Interrupt Enable Register
  - **PSC**: Prescaler Register, change the counting frequency by dividing the base clock
  - **ARR**: Auto-Reload Register, value at which the timer will reset its counter to 0 and generate an interrupt
