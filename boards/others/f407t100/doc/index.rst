.. zephyr:board:: f407t100

Overview
********

The Puzhong F407 T100 board features an ARM Cortex-M4 based STM32F407ZGT6 MCU
with a wide range of connectivity support and configurations. Here are some
highlights of the board:

- STM32F407ZGT6 microcontroller in LQFP144 package
- 168 MHz max CPU frequency
- 1024 kB Flash
- 192 kB SRAM including 64 kB of core coupled memory
- 8 MHz system crystal and 32.768 kHz RTC crystal
- Two user LEDs (PF9, PF10)
- Three push-buttons: K0 (PE4), K1 (PE3) and WK_UP (PA0)
- W25Q16 SPI NOR flash
- AT24C02 I2C EEPROM
- Micro SD card slot on the SDIO interface
- USB OTG full-speed connector
- FSMC TFT-LCD interface with XPT2046 touch controller
- nRF24L01 socket
- JTAG/SWD debug header

More information about the STM32F407ZG SoC can be found here:
- `STM32F407ZG on www.st.com`_

Supported Features
==================

.. zephyr:board-supported-hw::

Pin Mapping
===========

F407 T100 has 7 GPIO controllers. These controllers are responsible for pin
muxing, input/output, pull-up, etc.

Default Zephyr Peripheral Mapping:
----------------------------------

.. rst-class:: rst-columns

- UART_1_TX : PA9
- UART_1_RX : PA10
- LD1 : PF9
- LD2 : PF10
- K0 : PE4
- K1 : PE3
- WK_UP : PA0
- SPI1_SCK : PB3
- SPI1_MISO : PB4
- SPI1_MOSI : PB5
- SPI1_NSS : PB14
- I2C1_SCL : PB8
- I2C1_SDA : PB9
- SDIO_D0 : PC8
- SDIO_D1 : PC9
- SDIO_D2 : PC10
- SDIO_D3 : PC11
- SDIO_CK : PC12
- SDIO_CMD : PD2
- USB_DM : PA11
- USB_DP : PA12

System Clock
============

The F407 T100 system clock can be driven by an internal or external oscillator,
as well as the main PLL clock. By default the system clock is driven by the
PLL at 168 MHz, derived from the 8 MHz high-speed external clock.

Serial Port
===========

The Zephyr console output is assigned to UART1 (PA9/PA10) at 115200 8N1.

Open the console with ``picocom``:

.. code-block:: console

   picocom -b 115200 --lower-rts --lower-dtr /dev/ttyUSB0

The CH340 ``DTR``/``RTS`` lines are wired to the reset/boot circuit, so opening
the port can leave the MCU in the system bootloader. After starting the
terminal, press the board reset button or run ``st-flash --freq=1000 reset`` to
boot the application.

Programming and Debugging
*************************

.. zephyr:board-supported-runners::

Applications for the ``f407t100`` board configuration can be built and flashed
in the usual way (see :ref:`build_an_application` and :ref:`application_run`
for more details).

Flashing
========

The F407 T100 board can be programmed through its ST-Link compatible SWD
header.

Flashing with st-flash
----------------------

The image can also be written directly with ``st-flash``:

.. code-block:: console

   st-flash --connect-under-reset --reset --format ihex write \
       build/f407t100/zephyr/zephyr.hex

Here is an example for the :zephyr:code-sample:`blinky` application.

.. zephyr-app-commands::
   :zephyr-app: samples/basic/blinky
   :board: f407t100
   :goals: build flash

You should see user LED LD1 blinking.

Debugging
=========

You can debug an application in the usual way.  Here is an example for the
:zephyr:code-sample:`hello_world` application.

.. zephyr-app-commands::
   :zephyr-app: samples/hello_world
   :board: f407t100
   :maybe-skip-config:
   :goals: debug

.. _STM32F407ZG on www.st.com:
   https://www.st.com/en/microcontrollers-microprocessors/stm32f407zg.html
