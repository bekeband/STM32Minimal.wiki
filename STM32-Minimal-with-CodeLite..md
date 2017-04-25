
## First Step: Indicator LED blinking on STM32F103C8 minimal board


# Introduction

My system is Linux founded, Eclipse IDE with GNU ARM installed following the http://gnuarmeclipse.github.io/ guide. This is excellent way of complete ARM system build. 
Since my seriously computer failed, I am forced to use a HP250 laptop, with 2 GB RAM, and Intel(R) Celeron(R) CPU 1000M @ 1.80GHz processor, whitch is very poor performance for Ubuntu 15.10. and Eclipse. Till end of reballing (or trashing) my processor, I can't use the sophisticated Eclipse IDE, instead of the simplified enviroment that called CodeLite IDE.
Devices:
1. Mini ST-Link V2 Stlink Emulator Downloader Programming STM8 STM32 w/ Metal Shell. Note! Check the connect 
guide on metal house, because there are less two alternative of connecting.
2. STM32F103C8T6 STM32 Mini System Development Board Module


# Preliminary
Mini STLINK you can success connected if you follow the good [STLINK for STM32](https://github.com/rogerclarkmelbourne/Arduino_STM32/wiki/Programming-an-STM32F103XXX-with-a-generic-%22ST-Link-V2%22-programmer-from-Linux) guide from Roger Clark. 
This guide embed instructions the openocd download and install as well! Naturally you must an arm c compiler for example GNU Tools for ARM Embedded Processors 5. Thats you can download from https://launchpad.net/gcc-arm-embedded/+download   
After the [CodeLite](http://codelite.org/LiteEditor/Repositories) IDE install, make the workspace, and first project directory.  My workspace directory is:
$HOME/CLWorkSpace
We have one more step download the STM32 HAL and CMSIS driver from st site, whitch You can download the ST32F103XX CMSIS, and HAL driver from [st](http://www.st.com/content/st_com/en/products/embedded-software/mcus-embedded-software/stm32-embedded-software/stm32cube-embedded-software/stm32cubef1.html) homepage. We must have to free register in st.com. The STM32Cube_FW_F1_V1.4.0 I unzipped and copied to my CLWorkSpace directory, but this is not mandatory. 

# Make first project
With CodeLite make the project for ex.: FirstProject (Use Others → non-code project template).

![](https://github.com/bekeband/images/blob/master/OpenProject.png?raw=true)


Then must be introduced to the IDE the gcc-arm toolchain. 
This is very simple, only we must select Settings → Build Settings table, and insert a new builder (green + button), and must set the working directory.  

![](https://github.com/bekeband/images/blob/master/InsertARMGCC.png?raw=true)

After Open, the CodeLite ask the symbolic name of building set. We might leave the original opportunity. Finally show below:

![](https://github.com/bekeband/images/blob/master/ShowARMGCC.png?raw=true)

Make you some virtual folders (right button on project and floating menu → New Virtual Folder):
* CMSIS: system files the CMSIS.
* src: my project files will be linked here,
* linker: for the linker files. No matter, only easy readable.
* HAL: HAL driver files.  HAL files will linked here.


The CMSIS dir I already inserted startup_stm32f101xb.s assembler file. (CMSIS → Right button→ Add an Existing File… → Select from list → OK) 
 
# Compile the startup assembler file

If we try to build program we get below errors:

    /bin/sh -c 'make -e -f  Makefile'
    ----------Building project:[ FirstProject - Debug ]----------
    …
    Templates_gcc_startup_stm32f101xb.s.o:(.text+0x0): undefined reference to `_sidata'
    …
    Templates_gcc_startup_stm32f101xb.s.o:(.text+0x4): undefined reference to `_sdata'
    …
    Templates_gcc_startup_stm32f101xb.s.o:(.text+0xc): undefined reference to `_sbss'
    …
    Templates_gcc_startup_stm32f101xb.s.o:(.text+0x10): undefined reference to `_ebss'
    …
    (.text.Reset_Handler+0x26): undefined reference to `SystemInit'
    …
    (.text.Reset_Handler+0x2e): undefined reference to `main'
    ....
    Makefile:4: recipe for target 'All' failed
    make: *** [All] Error 2
    ====12 errors, 0 warnings====

Create the main.c file and create empty main() procedure – src folder → right button → Add a New File → select c type file → main.c → OK. The main.c file may contain the int main() {return 0;} - 
, then set linker ld script. For this right button of project → settings → Linker options → Enter other options → -T $WorkspacePath)/../STM32Cube_FW_F1_V1.4.0/Drivers/CMSIS/Device/ST/STM32F1xx\
/Source/Templates/gcc/linker/STM32F103XB_FLASH.ld  → OK   
(Naturally the path first part (till /Drivers) must be correspond to the copied STMCube files.)

 If we try again build program we have below errors:

    /bin/sh -c 'make -e -f  Makefile'
    ----------Building project:[ FirstProject - Debug ]----------
    ...
    /usr/local/gcc-arm-none-eabi-5_4-2016q3/bin/../lib/gcc/arm-none-eabi/5.4.1/../../../../arm-none 
    eabi/bin/ld:/home/bekeband/CLWorkSpace/STM32Workspace/..
    /STM32Cube_FW_F1_V1.4.0/Drivers/CMSIS/Device/ST/STM32F1xx/Source/Templates/gcc/linker
    /STM32F103XB_FLASH.ld:29: syntax error
    ...
    make: *** [All] Error 2
    ====2 errors, 0 warnings====

Open STM32F103XB_FLASH.ld:

    **  (c)Copyright Atollic AB.
    **  You may use this file as-is or modify it according to the needs of your
    **  project. This file may only be built (assembled or compiled and linked)
    **  using the Atollic TrueSTUDIO(R) product. The use of this file together
    **  with other tools than Atollic TrueSTUDIO(R) is not permitted.
    **
    *****************************************************************************
    */
     0
    /* Entry Point */
    ENTRY(Reset_Handler)


THE '0' character(s) is the reason(s) of the syntact error(s). I don't know what does it mean, and what is reason? I think this characters does not matter for Atollic compiler... (The note of “The use of this file together with other tools than Atollic TrueSTUDIO(R) is not permitted.” does not permit use the original file nor.) 
So I had copy the file to my project folder, and I selected out these “0” characters, then I overwritten the original path of linker script, and changed the file to link of my project linker virtual folder. My linker script option is: -T $(ProjectPath)/STM32F103XB_FLASH.ld 
(Else  often the linker script might be changed, or might be multiplication.)

But build our simple utility! Oops several errors again:
    ...

    (.text.Reset_Handler+0x26): undefined reference to `SystemInit'
    …
    eabi/lib/libc.a(lib_a-exit.o): In function `exit':
    exit.c:(.text.exit+0x2c): undefined reference to `_exit'
    collect2: error: ld returned 1 exit status
    FirstProject.mk:76: recipe for target 'Debug/FirstProject.elf' failed
    make[1]: *** [Debug/FirstProject.elf] Error 1
    make[1]: Leaving directory '/home/bekeband/CLWorkSpace/STM32Workspace/FirstProject'
    Makefile:4: recipe for target 'All' failed
    make: *** [All] Error 2
    ====3 errors, 0 warnings====

The SystemInit is not surprize, because that places in further linked source.  The _exit is the standard procedure of C and we haven't necesseary now. You can enable garbage collection of unused input sections with -Xlinker –gc-sections (-Xlinker is annotate, that next parameter sounds for linker!). 

The linker options are coming: -T $(ProjectPath)/STM32F103XB_FLASH.ld -Xlinker –gc-sections

#  System init coming up, and setting minimal compiler options.
The SystemInit procedure locate into system_stm32f1xx.c file that includes the file!
Right Click on CMSIS → Add an Existing File… → Open   system_stm32f1xx.c → OK
, and add to include path
$WorkspacePath)/../STM32Cube_FW_F1_V1.4.0/Drivers/CMSIS/Device/ST/STM32F1xx/Include, and $(WorkspacePath)/../STM32Cube_FW_F1_V1.4.0/Drivers/CMSIS/Include

Build
    ….
    Device/ST/STM32F1xx/Include/stm32f1xx.h:159:3: error: #error "Please select first the target STM32F1xx 
    device used in your application (in stm32f1xx.h file)"
    #error "Please select first the target STM32F1xx device used in your application (in stm32f1xx.h file)"
    ….
    make: *** [All] Error 2
    ====2 errors, 1 warnings====

Device select symbol table locate in CubeF1 documentation's STM32CubeF1GettingStarted.pdf file Table 1. Macros for STM32F1 table. The STM32F103C8 macro is STM32F103xB. Define this macro!
Right click on Project → Settings → Compiler → Preprocessors → add STM32F103xB symbol → OK.

# Mandatory compiler and linker options.
The minimal compiler options are: -mthumb -mcpu=cortex-m3 -march=armv7-m
The minimal linker options are: -Xlinker –gc-sections -mthumb -mcpu=cortex-m3 

# Adding hex and map and disasm file. (And we watch out these! Not mandatory, but useful.)
Ifyou want to make hex file add the objcopy PostBuild function. Right click on Project → Settings → Post Build to “/usr/local/gcc_arm/arm-none-eabi-objcopy -O ihex $(IntermediateDirectory)/$(ProjectName).elf $(IntermediateDirectory)/$(ProjectName).hex” → OK!
Even useful the disassemble of binary file. Add this line for this (if you want):  /usr/local/gcc_arm/arm-none-eabi-objdump -d -f $(IntermediateDirectory)/$(ProjectName).elf > $(IntermediateDirectory)/$(ProjectName).lst

To the display of program size run the size program int the post buid screen!


The map file also useful to debug, and optimize therefore set it, add the linker options: 
-Xlinker -Map=$(IntermediateDirectory)/$(ProjectName).map


Furthermore it is good idea to create int my project window a virtual folder – for example name as called Debug - of watching theese files. 

# Insert HAL functions
At now the simple pupose of this guide the LED blinker program. Of course we must have adding files and its file's header include path. (….STM32Cube_FW_F1_V1.4.0/Drivers/STM32F1xx_HAL_Driver/Inc)
We will need necesseary the 
1. stm32f1xx_hal.c		( HAL_Tick, HAL_Init procedures)
2. stm32f1xx_hal_cortex.c	( HAL_NVIC_SetPriorityGrouping,  HAL_SYSTICK_Config, HAL_NVIC_SetPriority) 
3. stm32f1xx_hal_gpio.c	(GPIO procedures.)
4. stm32f1xx_hal_rcc.c		(RCC procedures. )
Add theese files link to HAL virtual folder. 

This is include path's dialog.
![Include path dialog](https://github.com/bekeband/images/blob/master/IncludePathDialog.png?raw=true)

The Systick interrupt procedure - used to HAL_Delay - demand that we must be defined the Systick interrupt handler. The handler contains simple code and we might be write into main.c file.

     void SysTick_Handler(void)
     {
       HAL_IncTick();
     }

Build program!

    fatal error: stm32f1xx_hal_conf.h: No such file or directory
     #include "stm32f1xx_hal_conf.h"

As you can see the compiler does not found the hal configuration file. Furtunately the HAL provider provide for our a configuration template file (called stm32f1xx_hal_conf_template.h), whitch we can copy and rename to our source place. Include this file to include virtual folder as well, for easy handling.

![Total project](https://github.com/bekeband/images/blob/master/TotalProject.png?raw=true)

Let's look around in the stm32f1xx_hal_con.h header file!
The inportant define is the HSE_VALUE that 8000000 (not defined  USE_STM3210C_EVAL), this still appropriate for our STM32F103C8T8 minimal board. Since we have not STM3210C_EVAL and we will not use, remove this define, and write the direct HSE value. 
The rest of contents in file are not important now.
    ….
    #if !defined  (HSE_VALUE) 
      #define HSE_VALUE    ((uint32_t)8000000) /*!< Value of the External oscillator in Hz */
    #endif /* HSE_VALUE */
    ….

So the whole main program is:



    /* The indicator LED connect to C port 13-th PIN */

    #include "stm32f1xx_hal.h"
    /* MACRO for LED ON-OFF functions */
    #define IND_LED_ON()		HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET)
    #define IND_LED_OFF()		HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET)

    /* We must be defined the SysTick handler, because the HAL library does not 
     * define 'standard' Systick handler, so the Systick interrupt procedure goes 
     * to infinity cycle.  
     * */
 
    void SysTick_Handler(void)
    {
      HAL_IncTick();
    }

    /**
     System Clock, and osc configuration for 8000000 Hz Minimal STM 32 board.
      */
    void SystemClock_Config(void)
    {
      RCC_ClkInitTypeDef clkinitstruct = {0};
      RCC_OscInitTypeDef oscinitstruct = {0};
  
      /* Enable HSE Oscillator and activate PLL with HSE as source */
      oscinitstruct.OscillatorType  = RCC_OSCILLATORTYPE_HSE;
      oscinitstruct.HSEState        = RCC_HSE_ON;
      oscinitstruct.HSEPredivValue  = RCC_HSE_PREDIV_DIV1;
      oscinitstruct.PLL.PLLState    = RCC_PLL_ON;
      oscinitstruct.PLL.PLLSource   = RCC_PLLSOURCE_HSE;
      oscinitstruct.PLL.PLLMUL      = RCC_PLL_MUL9;
      if (HAL_RCC_OscConfig(&oscinitstruct)!= HAL_OK)
      {
        /* Initialization Error */
        while(1);
      }

      /* Select PLL as system clock source and configure the HCLK, PCLK1 and PCLK2 
         clocks dividers */
      clkinitstruct.ClockType = (RCC_CLOCKTYPE_SYSCLK | RCC_CLOCKTYPE_HCLK | RCC_CLOCKTYPE_PCLK1 | RCC_CLOCKTYPE_PCLK2);
      clkinitstruct.SYSCLKSource = RCC_SYSCLKSOURCE_PLLCLK;
      clkinitstruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
      clkinitstruct.APB2CLKDivider = RCC_HCLK_DIV1;
      clkinitstruct.APB1CLKDivider = RCC_HCLK_DIV2;  
      if (HAL_RCC_ClockConfig(&clkinitstruct, FLASH_LATENCY_2)!= HAL_OK)
      {
        /* Initialization Error */
        while(1);
      }
    }

    /* @brief  Indicator LED port configuration.
     * The indicatorLED is PC port 13-th pin.*/
    void InitIndicatorLED()
    {
      GPIO_InitTypeDef  gpioinitstruct = {0};
	    /* C port clock enable */
      __HAL_RCC_GPIOC_CLK_ENABLE();

      /* configure LED port GPI/O */
      gpioinitstruct.Pin        = GPIO_PIN_13;
      gpioinitstruct.Mode       = GPIO_MODE_OUTPUT_PP;
      gpioinitstruct.Speed      = GPIO_SPEED_FREQ_HIGH;
      HAL_GPIO_Init(GPIOC, &gpioinitstruct);
      IND_LED_OFF();
    }

    int main()
    {
	    HAL_Init();
	    SystemClock_Config();
	    InitIndicatorLED();
	    while (1)
	    {	/* Blinking LED */
		    IND_LED_ON();
		    /*First LED on. If on the LED we are sure that program reached this point. */
		    HAL_Delay(500);
		    /* 50 percent duty cycle LED lighting. If we took any mistake of clock, we 
		    will seen any half-light cindering or something else. */
		    IND_LED_OFF();
		    HAL_Delay(500);
	    }		
	
	    return 0;
    }

Build the program!

    make[1]: Leaving directory '/home/bekeband/CLWorkSpace/STM32Workspace/FirstProject'
    make[1]: Entering directory '/home/bekeband/CLWorkSpace/STM32Workspace/FirstProject'
    Executing Post Build commands ...
    /usr/local/gcc_arm/arm-none-eabi-objcopy -O ihex ./Debug/FirstProject.elf ./Debug/FirstProject.hex
    /usr/local/gcc_arm/arm-none-eabi-size ./Debug/FirstProject.elf
      text	   data	    bss	    dec	    hex	filename
      10640	   1084	   1568	  13292	   33ec	./Debug/FirstProject.elf
    /usr/local/gcc_arm/arm-none-eabi-objdump -d -f ./Debug/FirstProject.elf > ./Debug/FirstProject.lst
    Done
    make[1]: Leaving directory '/home/bekeband/CLWorkSpace/STM32Workspace/FirstProject'
    ====0 errors, 0 warnings====

Let's try the program!
Make the below wroted openocd.cfg file to Project directory:

    source [find interface/stlink-v2.cfg]
    source [find target/stm32f1x.cfg]

, then plug in the stlink-v2 board with STM32 minimal board, and start openocd program from command line, then start in an another terminal a telnet command: telnet localhost 4444

We might look something below:

![Start openocd program](https://github.com/bekeband/images/blob/master/StartOpenocd.png?raw=true)
Stop the program running.
    reset halt
    stm32f1x.cpu: target state: halted
    target halted due to debug-request, current mode: Thread 
    xPSR: 0x01000000 pc: 0x08002720 msp: 0x20004ffc
    > 

Load and write flash memory the program:

    >flash write_image erase Debug/FirstProject.elf
    auto erase enabled
    device id = 0x20036410
    flash size = 64kbytes
    stm32f1x.cpu: target state: halted
    target halted due to breakpoint, current mode: Thread 
    xPSR: 0x61000000 pc: 0x2000003a msp: 0x20004ffc
    wrote 12288 bytes from file Debug/FirstProject.elf in 0.788076s (15.227 KiB/s)
    >
, then run the program:

     > reset run

And (I hope) LED is blinking.
# Summary
For success you may you should pay attention theese things:
* Compiler and linker options: It is not enough to define cpu, and architecture the compiler but define also linker. If you not defined to linker the -mcpu=cortex-m3 -march=armv7-m, then the linker will linking not appropriate c library.
* You must define systick interrupt handler, because the startup_stm32f103xb.s file the Systick_handler overdefined the default handler (infiniti loop).

