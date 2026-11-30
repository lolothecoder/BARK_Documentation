BYTE SPIne
==========

The **SPIne** is the link between the Jetson Orin Nano and the twelve motors (SteadyWin GIM8108-8). It creates **four independent CAN buses, one per leg**. Each bus has its own STM32F072 microcontroller and TCAN1042HV transceiver.

.. image:: /assets/electronics/spine_3d.png
   :width: 700px
   :align: center

|

* **Design files:** `BYTE_SPIne/ <https://github.com/JohnanLuca02/BYTE_Electronics/tree/main/BYTE_SPIne>`_ (Altium, 4 layers, JLCPCB assembly)
* **Full documentation (sizing, layout):** `BYTE_SPIne_Documentation.pdf <https://github.com/JohnanLuca02/BYTE_Electronics/blob/main/BYTE_SPIne/Documentation/BYTE_SPIne_Documentation.pdf>`_
* **Signal integrity report:** `BYTE_SPIne_SI_Simulation.pdf <https://github.com/JohnanLuca02/BYTE_Electronics/blob/main/BYTE_SPIne/Documentation/BYTE_SPIne_SI_Simulation.pdf>`_
* **Schematic:** `BYTE_SPIne_Schematic.pdf <https://github.com/JohnanLuca02/BYTE_Electronics/blob/main/BYTE_SPIne/Documentation/BYTE_SPIne_Schematic.pdf>`_

.. note::

   **Current status (26 November 2026)**

   * **USB mode (candleLight): tested and validated.** The board works without errors through the on-board USB hub.
   * **SPI mode: not tested yet.** The SPI firmware and the SPI bench tests are still to be done.

----

Two Operating Modes
-------------------

The same board works in two modes:

* **USB mode (development, used today):** the four MCUs are connected to the Jetson through an on-board 4-port USB hub (SL2.1A). Each MCU runs the open-source `candleLight <https://github.com/candle-usb/candleLight_fw>`_ firmware and shows up in Linux as a standard SocketCAN interface (``can0`` to ``can3``, ``gs_usb`` driver). No driver has to be written on the Jetson.
* **SPI mode (final):** the four MCUs are SPI slaves on the two SPI controllers of the Jetson 40-pin header. The MCU runs the fast CAN loop itself, and the Jetson only exchanges setpoints and motor states.

The board is powered by the Jetson itself, from USB or from the 5 V pins of the 40-pin header (ideal-diode OR-ing, LM66100), so it works in both modes.

----

Rules for Correct Use
---------------------

.. important::

   **Wiring and setup**

   1. The GND of the SPIne must be **common with the ground of the motor power supply**. Without a common reference, the CAN voltage range can be exceeded.
   2. On each leg, enable the CAN termination **only on the last motor** (the Knee). All motors must run at **1 Mbit/s**.
   3. Connect and disconnect the ribbon cables **only with the robot switched off**, and handle the board with ESD precautions.
   4. At most **0.1 A** may be drawn from pin 1 of P3 (3.3 V). **Do not add any other load on the 5 V rail**: the board already uses almost all of the 0.5 A the Jetson can give.

   **Jetson (SPI mode)**

   5. Enable the two SPI controllers once with ``sudo /opt/nvidia/jetson-io/jetson-io.py``, then reboot (by default the SPI pins are GPIOs). Keep the SPI clock between 1 and 4 MHz, and the ribbon cable shorter than 15–20 cm.

   **Firmware (SPI mode)**

   6. Clock from the 8 MHz crystal (HSE), Serial Wire debug enabled, SPI and SPI_INT pins at low output speed.
   7. An MCU whose NSS is high must release MISO (high impedance). This must be checked on the bench.
   8. CRC, sequence counter and a communication watchdog must be implemented before the robot is operated in SPI mode.

----

Architecture
------------

.. code-block:: text

                    ┌── USB ──► USB hub (SL2.1A) ──► MCU 1..4 (USB)
   Jetson Orin Nano ┤
                    ├── SPI0 ──► MCU 1, MCU 2
                    └── SPI1 ──► MCU 3, MCU 4

   each MCU (STM32F072) ──► TCAN1042HV ──► CAN bus ──► 3× GIM8108-8 (one leg)

   Jetson 5 V (header) + USB VBUS ──► OR-ing (2× LM66100) ──► 5 V rail ──► AMS1117 ──► 3.3 V rail

Each channel has:

* an **8 MHz crystal**: the internal oscillator of the STM32 is not accurate enough for CAN at 1 Mbit/s without USB;
* a **split 120 Ω CAN termination** on the board (the SPIne is always the first node of the bus) and a PESD1CAN ESD protection;
* a **SWD header** (P1: 3V3, SWDIO, SWCLK, NRST, GND) for an ST-Link;
* a **RESET** button and a **BOOT** button (hold BOOT at reset to start the USB DFU bootloader, used to flash candleLight);
* a green and a yellow status LED.

**CAN connector (J1, JST PH 3-pin):** pin 1 = GND, pin 2 = CANL, pin 3 = CANH (marked ``H L G`` on the board). The pinout of the cable against the SteadyWin connector still has to be checked.

**Bus load:** each leg sends 3 motors × 2 frames per control cycle. At 1 Mbit/s this gives a bus load of 67–81 % at a 1 kHz control rate, or 33–41 % at 500 Hz. A 1 kHz loop is possible only because each leg has its own bus.

----

Connection to the Jetson
------------------------

The SPIne connects to the Jetson 40-pin header (J12) with a 40-way IDC ribbon cable on the shrouded header **P2** (it cannot be plugged in reversed). The pinout is straight-through.

.. list-table::
   :header-rows: 1

   * - Channel
     - Jetson bus
     - SCK / MOSI / MISO (pin)
     - NSS (pin)
     - INT (pin)
   * - CAN A1
     - SPI0
     - 23 / 19 / 21
     - 24 (CS0)
     - 29
   * - CAN A2
     - SPI0
     - 23 / 19 / 21
     - 26 (CS1)
     - 31
   * - CAN B3
     - SPI1
     - 13 / 37 / 22
     - 18 (CS0)
     - 32
   * - CAN B4
     - SPI1
     - 13 / 37 / 22
     - 16 (CS1)
     - 33

5 V on pins 2 and 4. GND on pins 6, 9, 14, 20, 25, 30, 34, 39.

Breakout Header P3
~~~~~~~~~~~~~~~~~~

The SPIne uses most of the Jetson header. The Jetson signals it does not use are routed one-to-one to the 2×10 header **P3**, where the :doc:`Rib <Rib>` plugs in.

.. list-table::
   :header-rows: 1

   * - Pin
     - Signal (J12 pin)
     - Pin
     - Signal (J12 pin)
   * - 1
     - 3V3_Jetson (1, 17)
     - 2
     - GND
   * - 3
     - I2C1_SDA (3)
     - 4
     - I2C1_SCL (5)
   * - 5
     - I2C0_SDA (27)
     - 6
     - I2C0_SCL (28)
   * - 7
     - GND
     - 8
     - GND
   * - 9
     - UART1_TXD (8)
     - 10
     - UART1_RXD (10)
   * - 11
     - UART1_RTS (11)
     - 12
     - UART1_CTS (36)
   * - 13
     - GND
     - 14
     - GPIO09 (7)
   * - 15
     - GPIO12 / PWM (15)
     - 16
     - I2S0_SCLK (12)
   * - 17
     - I2S0_FS (35)
     - 18
     - I2S0_DIN (38)
   * - 19
     - I2S0_DOUT (40)
     - 20
     - GND

The 5 V rail is **not** available on P3: the 0.5 A budget of the Jetson header is reserved for the SPIne. Pin 1 (3.3 V) is limited to 0.1 A.

----

Firmware
--------

* **USB mode:** candleLight, built for the SPIne pinout. The patch that adds the ``BYTE_SPIne`` board to candleLight is in `Firmware/BYTE_SPIne_candleLight.patch <https://github.com/JohnanLuca02/BYTE_Electronics/blob/main/BYTE_SPIne/Firmware/BYTE_SPIne_candleLight.patch>`_.
* **SPI mode:** not tested yet. The recommended design: the MCU owns the CAN loop and keeps the last valid setpoint if a packet is late; SPI packets have a fixed length, a CRC and a sequence counter, and use circular DMA; a watchdog puts the motors in a safe state (zero torque or damping) if no valid packet arrives within a few milliseconds; the Jetson uses the PREEMPT_RT kernel. The full STM32CubeMX configuration is in the documentation.

**LEDs:** red (DS1) = USB VBUS present. Green and yellow (one pair per channel) = status / CAN activity, defined by the firmware.

----

Next Steps
----------

* Bench tests of the SPI mode: MISO release with two MCUs on the same bus; SCK checked with an oscilloscope with the final ribbon cable; SPI link at 1 kHz for 10 minutes with zero lost packets.
* Measure the stability of the 3.3 V rail, and the 5 V rail under full CAN load from both sources.
* Check the CAN cable pinout (``H L G``) against the SteadyWin connector, and that only the last motor of each leg is terminated.
* Version 1.1: fixes from the bench tests and schematic clean-up.
