# Timer
- Clock : Fréquence de base du timer. Spécifique au timer utilisé --> se trouve dans la datasheet/reference manual
- Prescaler (TIMx->PSC) : Diviseur de la clock pour obtenir une fréquence de comptage.
- Fréquence : Fréquence de comptage effective du timer. Est égale à clock/prescaler.
- Valeur maximale du compteur (TIMx->ARR): le timer compte de 0 à cette valeur. Quand le compteur atteint cette valeur, il est remis à 0 et le timer génère une interruption.

# Exemple
- Un timer avec clock c=42MHz doit générer une interruption à f_int=1Hz. Le prescaler p et la valeur maximale de comptage doivent être calculées tels que : c/p/m=c/(p*m)=f_int. f_count=c/p donne la fréquence de comptage. Le timer compte de 0 jusqu'à m, à la fréquence f_count.
  - On peut choisir ici p=42'000, donc f_count=1kHz, et m=1000 de façon à avoir f_int=1Hz.
  - On peut aussi choisir p=1, donc f_count=42'000'000 et m=42'000'000 de façon à obtenir f_int=1Hz.
- La datasheet et le reference manual donnent les valeurs possibles du prescaler et de la valeur maximale.
- Vous ne pouvez donc pas choisir n'importe quelles valeurs, et devez trouver p et m pour résoudre l'équation f_int=c/p/m ET p,m appartiennent aux valeurs autorisées (Exemple pour le STM32, timer 6-7 : Prescaler et valeur max. codés sur 16 bits, donc pouvant avoir des valeurs de 0 à 65535. Le cas 2 de l'exemple n'est donc pas viable car 42'000'000 n'est pas codable avec 16 bits).

# TIMER7
- Before you can access the timer registers you have to enable the clock. TIM7 is connected to APB1
as it is shown for instance in the block diagram of the microcontroller in the datasheet, so you have
to set the TIM7EN enable bit in RCC->APB1ENR.
- Every interrupt must be enabled in the Nested vectored interrupt controller (NVIC) in order to
generate an interrupt. To do this just call the provided function NVIC_EnableIRQ(TIM7_IRQn) with
the interrupt number as argument, in this case TIM7_IRQn (IRQ stands for Interrupt ReQuest). The
interrupt number is defined in the enum IRQn_Type in the header file stm32f407xx.h.
15
- Then, you need to implement the interrupt service routine (ISR) which is a predefined function,
in this case void TIM7_IRQHandler(void). The address of the interrupt routines is placed in the
interrupt vector table, which is defined in the file TP1_blinky/ST/startup_stm32f407xx.s. By
implementing the interrupt handler the default handler is overwritten.
- Now you can start configuring the TIM7 timer using following registers:
  - CR1: Control Register 1, configure and enable the timer.
  - DIER: DMA/Interrupt Enable Register.
  - PSC: Prescaler Register, change the counting frequency by dividing the base clock.
  - ARR: Auto-Reload Register, value at which the timer will reset its counter to 0 and generate
an interrupt.
