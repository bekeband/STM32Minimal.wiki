# Interrupt handlers
The interrupt, and exceptions handlers very important for programs, because an unexpected exception runs to infinity cycle the program running. We can't know when stopped the program, what did run the wrong, etc. We have still an "unused" LED on the Minimal board (maybe not too "minimal"). We are going to use this to error indicator.   This is a very simple manner for error indicate, in systems that is not used display, or if system into init state where display is not initialized while. The Tick Init procedure to flash the indicator LED ($error_number times), then leaves the gap between two blinking series. In normal mode the led blinks 1 times. The exception handling we can set the error_number variable propriete on the error features. 
# Hardware fault exception handlers.
The default fault exception handlers we have not call default handler, (infiniti loop) we indicate the error and we hope, will all right turn.

      void HardFault_Handler(void)
      {
	/* div by zero ?? */
	if (SCB->CFSR & SCB_CFSR_DIVBYZERO)
	{
		error_number = HardFault_NUMBER;
		/* Let fast clear the div zero trap !! The blink remain, but the program 
		 * runing continue. */
		SCB->CCR &= ~SCB_CCR_DIV_0_TRP;
	} else
	{	/* else Reset (for example...) */
		SCB->AIRCR |= SCB_AIRCR_SYSRESETREQ_Msk;
	}
       }

# We try it the divide by zero. 
Write the little "amazing" program below to try the error exception:

      HAL_GPIO_WritePin(GPIOA, GPIO_PIN_13, 15 / 0); 

In compile time we have got an 'division by zero' warning, but we won't treat it. 
As load and run the program the LED (oops!) blinking 1 (normal running). As this reason, that (a bit surprise) we can setting the division by zero watch features, and default state is unchecked!! (I would not imagine before 30 years ago...) 
In debugger try the next sequence:

    monitor reset init
    stm32f1x.cpu: target state: halted
    target halted due to debug-request, current mode: Thread 
    xPSR: 0x01000000 pc: 0x080027f8 msp: 0x20004ffc

     (gdb) monitor mdw 0xE000ED14  Configuration and control register (SCB_CCR)
     0xe000ed14: 00000000 // Bit 4 DIV_0_TRP
     (gdb) monitor mww 0xE000ED14 0x10  // Set Bit 4 DIV_0_TRP
     (gdb) monitor mdw 0xE000ED14
     0xe000ed14: 00000010   // Check

     (gdb) continue 
     Continuing.

And the board blink 3 times. 

# Enable trap of divide by zero in initialize sequence.
In main program:

     	/* Enable the DIVZERO exception. */
        SCB->CCR |= SCB_CCR_DIV_0_TRP;

