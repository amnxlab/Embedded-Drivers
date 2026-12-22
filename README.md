# Embedded Drivers (STM32F4, bare metal)

Drivers for STM32F4 microcontrollers, written in C at register level from the STM32F4 reference manual. Each peripheral is a self-contained module built on the same layered (MCAL-style) structure, so the drivers read and extend the same way.

**Status:** learning and reference library. As published, the repository does **not build out of the box**: see [Build notes](#build-notes).

---

## Module structure

Every driver follows the same four-file pattern:

| File | Role |
|---|---|
| `XXX_interface.h` | Public API and the constants callers pass in |
| `XXX_config.h` | Compile-time configuration for that peripheral |
| `XXX_private.h` | Register map and internal definitions |
| `XXX_program.c` | Implementation |

Shared types and bit macros (`u8`, `u32`, `SET_BIT`, `GET_BIT`, ...) live in `core_lib/STD_TYPES.h` and `core_lib/BIT_MATH.h`.

## Drivers

| Folder | Peripheral or device | Main functions |
|---|---|---|
| `rcc` | Reset and clock control | `RCC_voidInitSysClk`, `RCC_voidEnablePeripheralClk`, `RCC_voidDisablePeripheralClk` |
| `gpio` | General-purpose I/O | `GPIO_voidSetPinMode`, `GPIO_voidSetPinType`, `GPIO_voidSetPinSpeed`, `GPIO_voidSetPinPUPDOption`, `GPIO_voidSetPinValueDirectAccess`, `GPIO_u8GetPinValue`, `GPIO_voidConfigureAlterFun` |
| `nvic` | Interrupt controller | `NVIC_voidEnablePerInt`, `NVIC_voidSetIntPriority`, `NVIC_voidSetPriorityConfig`, pending-flag control |
| `exti` | External interrupts | `EXTI_voidSetEXTIpinConfig`, `EXTI_VoidSetSenseControl`, line enable and disable |
| `systick` | SysTick timer | `STK_voidInit`, `STK_voidSetBusyWait`, single and periodic interval callbacks |
| `usart` | Serial communication | `USART_voidinti`, `USART_voidTransmit`, `USART_voidReceive` |
| `scheduler` | Cooperative task scheduler on SysTick | `Scheduler_voidCreatTesk`, `Scheduler_voidSchedulerStart`, `Scheduler_voidSchedulerStop` |
| `dac` | GPIO-based DAC output | `DAC_voidinti`, `DAC_voidSand` |
| `ir_sensor` | Infrared receiver | see `IR_interface.h` |
| `lcd_display` | Character LCD | see `LCD_interface.h` |
| `seven_segment` | 7-segment display | see `SEG7_interface.h` |
| `shift_register` | Serial-in shift register | see `STP_interface.h` |
| `led_matrix` | LED matrix, direct drive | see `LEDM_interface.h` |
| `led_matrix_shift` | LED matrix through shift registers | see `LEDM_STP_interface.h` |

`port/stm32f4/` holds STM32F4 project configuration files (`stm32f4xx_hal_conf.h`, `stm32f4xx_hal_msp.c`).

## Example

Blink a pin on GPIOA, using only the functions above (GPIOA's clock is bit 0 of the AHB1 enable register on STM32F4):

```c
#include "STD_TYPES.h"
#include "RCC_Interface.h"
#include "GPIO_Interface.h"
#include "STK_interface.h"

int main(void)
{
    RCC_voidInitSysClk();
    RCC_voidEnablePeripheralClk(AHB1, 0);            /* GPIOA clock */

    GPIO_voidSetPinMode(GPIOA, PIN5, OUTPUT);
    GPIO_voidSetPinType(GPIOA, PIN5, OUTPUT_PP);
    GPIO_voidSetPinSpeed(GPIOA, PIN5, OUTPUT_LS);

    STK_voidInit();

    while (1)
    {
        GPIO_voidSetPinValueDirectAccess(GPIOA, PIN5, PIN_SET);
        STK_voidSetBusyWait(1000000);
        GPIO_voidSetPinValueDirectAccess(GPIOA, PIN5, 0);
        STK_voidSetBusyWait(1000000);
    }
}
```

This example shows the calling pattern; it has not been compiled against the repository as it stands.

## Build notes

- The `.c` files include the shared headers as `../include/00-LIB/STD_TYPES.h` and `../include/00-LIB/BIT_MATH.h`, but those files are in `core_lib/`. Either point the includes at `core_lib/` or add `core_lib/` to the compiler's include path.
- Each driver folder must be on the include path for its `_interface.h`, `_config.h` and `_private.h`.
- Several `_config.h` files are placeholders; set the values your board needs before use.

## Related repositories

- [4-Bit-DAC-Driver](https://github.com/amnxlab/4-Bit-DAC-Driver): the DAC driver in the same structure, run on a NUCLEO-F411RE.
- [ArmAssemblyBasics](https://github.com/amnxlab/ArmAssemblyBasics): ARMv7-M assembly notes and labs.

Author: Ahmed Amin · [linkedin.com/in/amnxlab](https://www.linkedin.com/in/amnxlab/)
