BYTE Rib
========

The **Rib** is a small shield for the :doc:`SPIne <SPIne>`. The SPIne uses most of the Jetson 40-pin header, and routes the remaining Jetson signals (two I2C buses, a UART with flow control, I2S and two GPIOs) to its breakout header P3. The Rib plugs into P3 and turns those signals into ready-to-use sensor connectors, with ESD protection on every signal that leaves the board.

The board is **passive**: no regulator, no level translator, no pull-up resistors.

.. image:: /assets/electronics/rib_3d.png
   :width: 350px
   :align: center

|

* **Design files:** `BYTE_Rib/ <https://github.com/JohnanLuca02/BYTE_Electronics/tree/main/BYTE_Rib>`_ (Altium)
* **Documentation:** `BYTE_Rib_Documentation.pdf <https://github.com/JohnanLuca02/BYTE_Electronics/blob/main/BYTE_Rib/Documentation/BYTE_Rib_Documentation.pdf>`_
* **Schematic:** `BYTE_Rib.pdf <https://github.com/JohnanLuca02/BYTE_Electronics/blob/main/BYTE_Rib/BYTE_Rib.pdf>`_

.. note::

   **Current status (27 November 2026):** version 1.0 has been ordered (files frozen in ``Releases/v1.0-ordered/``). **Not tested yet.**

----

Key Data
--------

.. list-table::
   :widths: 30 70

   * - Board size
     - 38 × 73 mm, 2 layers, all components on the top side
   * - Mounting
     - 2 M3 holes (connected to GND)
   * - Supply
     - 3V3_Jetson from P1 pin 1 only (no other rail)

----

Connectors
----------

The input **P1** (2×10, 2.54 mm) has the same pinout as P3 of the SPIne (see :doc:`SPIne`). JST PH connectors have a 2 mm pitch.

.. list-table::
   :header-rows: 1

   * - Connector
     - Function
     - Pinout (pin 1 first)
   * - J2 (JST PH 4-pin)
     - I2C1
     - GND, 3V3, SDA, SCL
   * - J4 (JST PH 4-pin)
     - I2C0
     - GND, 3V3, SDA, SCL
   * - J5 (JST PH 5-pin)
     - UART1
     - GND, TXD, RXD (through a 1 kΩ resistor), RTS, CTS
   * - J6 (JST PH 6-pin)
     - I2S0
     - GND, 3V3, SCLK, FS, DIN, DOUT
   * - J1 (2-pin)
     - GPIO
     - GND, GPIO9
   * - J3 (2-pin)
     - GPIO / PWM
     - GND, GPIO12/PWM

The signal names are seen from the Jetson: TXD, DOUT and RTS are Jetson **outputs**; RXD, DIN and CTS are Jetson **inputs**. So when wiring a UART device, **cross the lines**: device RX to TXD, device TX to RXD, device CTS to RTS, device RTS to CTS.

**Protection:** four USBLC6-4SC6 ESD arrays (UART, GPIOs, both I2C buses, I2S). The 1 kΩ resistor on the UART receive line limits the current a device can push into the Jetson, for example when the device is powered and the Jetson is not. Test points TP1–TP7 on the I2C, UART and GPIO12 lines let you probe without unplugging the sensors.

----

Rules of Use
------------

.. important::

   * The 3.3 V on J2, J4 and J6 comes from the Jetson and is limited to **0.1 A in total**. Power bigger loads separately.
   * Connect and disconnect the Rib and the sensors **only with the robot switched off**.
   * All signals are **3.3 V**. Do not connect 5 V devices without a level translator. Most header signals go through TXB0108 translators on the Jetson carrier board, so any pull-up or pull-down must be **weaker than 50 kΩ**.

----

Bring-up Checklist
------------------

Still to be done on the ordered boards:

1. Visual inspection, and continuity from P1 to each connector.
2. Check that 3V3_Jetson is not shorted to GND, then power up through the SPIne.
3. I2C scan on both buses, with a sensor on J2 and J4.
4. UART loopback and communication with a device on J5 at the target baud rate (including the receive path through the 1 kΩ resistor).
5. I2S with a microphone or an amplifier on J6.
6. GPIO9 and GPIO12/PWM on J1 and J3.
