Good Boy Limiter (GBL)
======================

The **GBL** is the main power switch of BYTE. It sits between the battery and the four PDBs. Before the main relay closes, it pre-charges the PDB capacitors slowly, so there is no inrush current. It also handles the power switch, a controlled shutdown, and the clean shutdown of the Jetson. It is driven by an **ESP32-S3**.

.. image:: /assets/electronics/gbl_render.png
   :width: 700px
   :align: center

|

* **Design files:** `Good_Boy_Limiter/ <https://github.com/JohnanLuca02/BYTE_Electronics/tree/main/Good_Boy_Limiter>`_ (KiCad)
* **Full documentation (sizing, analysis, GBL 2.0):** `GBL_Documentation.pdf <https://github.com/JohnanLuca02/BYTE_Electronics/blob/main/Good_Boy_Limiter/GBL_Documentation/GBL_Documentation.pdf>`_
* **Firmware:** `Firmware/GBL_Firmware <https://github.com/JohnanLuca02/BYTE_Electronics/tree/main/Good_Boy_Limiter/Firmware/GBL_Firmware>`_ (production) and `Firmware/GBL_Firmware_emergency <https://github.com/JohnanLuca02/BYTE_Electronics/tree/main/Good_Boy_Limiter/Firmware/GBL_Firmware_emergency>`_ (temporary)

.. danger::

   **Current status (26 November 2026): read this before powering the robot.**

   The GBL v1 on the robot runs the **temporary emergency firmware**, not the production firmware. With the twelve motor drivers connected, the pre-charge cannot finish (see `Known Issue: Pre-charge Fails with the Motors`_), so this firmware closes the relay on a partly charged bus.

   **The robot must NOT be powered at 48 V (12S or 13S) until the GBL 2.0 is installed.** At 6S the relay closes on a step of about 18 V, and it has survived many on/off cycles. At 12S the step would be above 40 V: about five times the energy, and the relay contacts could weld. A welded relay can no longer be opened by the GBL or by the emergency stop (which acts on the relay coil). Only unplugging the battery would then disconnect the robot.

   The emergency firmware is built for 6S only and aborts the pre-charge above 26.1 V. Do not change this limit, do not select a 12S/13S pack, and do not remove the 100 kΩ UVLO resistor while this firmware is in use.

----

How It Works
------------

A mechanical relay alone cannot close on the empty PDB capacitors (7.92 mF in total): the inrush current would be thousands of amperes and would weld the contacts. A MOSFET alone could carry the current, but would heat up far too much at full load. So the GBL uses **both, in parallel**:

.. code-block:: text

   +48VIN --Rsns1--[Q1]--Rpre1 50Ω--+--> +48VOUT  (PDB capacitors, ~8 mF with 4 PDBs)
                    ^ LM5069         |
   +48VIN ----------[relay contacts]-+

1. **Pre-charge:** the relay is open. The LM5069 hot-swap controller turns on the MOSFET Q1 (STB15810), and the PDBs charge through the 50 Ω power resistor. The peak current is about 1 A and the time constant about 0.4 s.
2. **Relay closes:** when the PDB voltages stop rising, the ESP32 closes the relay. There is almost no voltage across the contacts, so there is no arc. 100 ms later Q1 is switched off.
3. **Controlled shutdown:** opening a DC relay under load also draws an arc. So the GBL switches Q1 on in parallel, opens the relay (the current moves to Q1), and switches Q1 off 200 ms later. The MOSFET does the actual interruption.

The relay is the external **100 A contactor** (12 V coil) shown in the power scheme. The GBL drives its coil.

----

Key Data
--------

.. list-table::
   :widths: 35 65

   * - Controller
     - ESP32-S3, USB-C for programming and logs
   * - Pre-charge
     - LM5069-2 hot-swap controller, Q1 STB15810, 50 Ω / 10 W wirewound resistor
   * - Pre-charge current
     - about 1 A peak, τ ≈ 0.4 s (50 Ω × 7.92 mF)
   * - Hardware limits (LM5069)
     - UVLO 38.25 V (rising) / 35.25 V (falling), OVLO 55.0 V, current limit 2.75 A, power limit 60 W, fault timer 47 ms
   * - Main path
     - external 100 A contactor, 12 V coil driven by a low-side MOSFET (GPIO38)
   * - Auxiliary supplies
     - LM5013 buck: 48 V → 12 V (relay coil). SY8120B buck: 12 V or USB 5 V → 3.3 V (ESP32), diode OR-ing so it works from USB alone
   * - Voltage sensing
     - 4 channels, one per PDB (100 kΩ / 4.7 kΩ divider, BAT54S clamps), range about 0 to 69 V

**LED color code:**

* **Red:** +48 V pre-charge rail is on
* **Yellow:** +3.3 V rail is on
* **Green:** relay is closed
* **Blue:** USB 5 V is present
* **Orange:** +12 V rail is on

----

Pins and Connections
--------------------

.. list-table::
   :header-rows: 1

   * - Signal
     - ESP32 pin
     - Notes
   * - Q1 enable
     - GPIO2
     - through Q2 on the UVLO pin of the LM5069. **GPIO2 = 1 → Q1 off**
   * - Relay
     - GPIO38
     - **1 → relay closed**
   * - PDB voltage sensing 1–4
     - GPIO4, GPIO6, GPIO15, GPIO17
     - ADC, 100 kΩ / 4.7 kΩ divider
   * - Power switch
     - GPIO1
     - J2 pin 9, to GND on J2 pin 10, internal pull-up
   * - UART to the Jetson
     - GPIO43 (TX), GPIO44 (RX)
     - J2 pin 1 TX, pin 3 RX, pin 2 GND

**Wiring to the Jetson** (115200 8N1, 3.3 V on both sides, no level shifter needed):

.. list-table::
   :header-rows: 1

   * - GBL J2
     - Jetson Orin Nano 40-pin header
   * - pin 1 TX (GPIO43)
     - pin 10 UART1 RX
   * - pin 3 RX (GPIO44)
     - pin 8 UART1 TX
   * - pin 2 GND
     - pin 6 GND

----

Firmware
--------

There are two firmware projects. Both use **ESP-IDF v5.5.4**.

* ``GBL_Firmware``: the **production** firmware. It refuses to close the relay if the pre-charge does not finish properly.
* ``GBL_Firmware_emergency``: a **temporary** firmware, the one running on the robot today. It is the same code, except for the pre-charge: it charges as far as it can, then closes the relay anyway. **6S only.** It will be deleted once the GBL 2.0 works.

**Build and flash** (from an ESP-IDF terminal, inside the firmware folder):

.. code-block:: bash

   idf.py build
   idf.py -p COM3 flash monitor

Exit the monitor with ``Ctrl+]``. In VS Code (ESP-IDF extension), open the firmware folder itself (``GBL_Firmware``), not ``Firmware/``, otherwise CMake finds no project.

**Configuration** (``idf.py menuconfig``, menu **GBL firmware**):

* **Application:** *Production* (power switch + state machine) or *Test-debug* (manual control from the serial monitor).
* **Battery pack:** 6S / 12S / 13S. The firmware derives all its voltage thresholds from this.

``sdkconfig`` is personal and not tracked by git. The shared defaults are in ``sdkconfig.defaults``. If a build behaves strangely after a pull, delete ``sdkconfig`` and rebuild.

Battery Pack and UVLO Resistor
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. important::

   **Change the hardware BEFORE flashing a different battery configuration.**

The hardware UVLO threshold of the LM5069 (about 38 V) is too high for a 6S pack. For 6S, an extra **100 kΩ resistor** is soldered between +48VIN and UVLO (test points TP9–TP2), which lowers the threshold.

.. list-table::
   :header-rows: 1

   * - Pack
     - Voltage range
     - 100 kΩ UVLO resistor
     - Q1 enabled / disabled
   * - 6S
     - 18.0 – 25.2 V
     - **soldered**
     - ~17.2 V / ~16.0 V
   * - 12S
     - 36.0 – 50.4 V
     - removed (may also stay, see below)
     - ~38.3 V / ~35.3 V
   * - 13S
     - 39.0 – 54.6 V
     - removed
     - ~38.3 V / ~35.3 V

* 6S without the resistor: Q1 never turns on and every pre-charge fails.
* 12S with the resistor still fitted: it works, but the hardware undervoltage lockout is lost. The firmware still protects the battery (see the table below).
* 13S: a full pack (54.6 V) is very close to the OVLO threshold (55 V). Raise R32 to about 220 kΩ before using 13S.

Thresholds used by the firmware:

.. list-table::
   :header-rows: 1

   * - Threshold
     - Per cell
     - 6S
     - 12S
     - 13S
   * - Minimum voltage to accept a pre-charge
     - 3.2 V
     - 19.2 V
     - 38.4 V
     - 41.6 V
   * - Maximum voltage (wrong pack or wrong config)
     - 4.35 V
     - 26.1 V
     - 52.2 V
     - 56.6 V
   * - Minimum voltage while on (under load, for 100 ms)
     - 3.0 V
     - 18 V
     - 36 V
     - 39 V
   * - Maximum spread between PDBs
     - 0.15 V
     - 0.9 V
     - 1.8 V
     - 2.0 V

The boot log shows the active configuration, e.g. ``Configured for a 6S LiPo, 19.2-26.1 V (UVLO resistor 100k must be SOLDERED)``.

Pre-charge Checks (Production Firmware)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

All PDBs are read every 20 ms. The pre-charge **aborts** (everything off) if:

* a PDB is still below 5 V after 300 ms (short circuit or faulty sensor);
* the PDBs differ by more than the allowed spread (one PDB is not charging);
* the charge settles below the battery minimum or above its maximum;
* the charge does not settle within 3 s.

The charge is complete when no PDB rises by more than 0.1 V in 200 ms. Independently of the application code, Q1 is always switched off after 3.5 s (watchdog), and there are at least 10 s between two pre-charges, to protect the 50 Ω resistor.

Production Behaviour
~~~~~~~~~~~~~~~~~~~~

* **Switch ON:** pre-charge, then relay closed.
* **Switch OFF:** the GBL first asks the Jetson to shut down (it sends ``GBL:SHUTDOWN`` on the UART). The Jetson replies ``JETSON:ACK`` and powers off; the GBL waits 20 s, then opens the line. If there is no reply within 2 s, the line opens right away.
* **Switch already ON at boot:** nothing starts until it is turned OFF and ON again. A reset never re-powers the line on its own.
* **After a fault:** the line stays off until the switch is turned OFF. There is no automatic retry.
* The power switch is **not** the emergency stop. The emergency stop cuts the contactor coil in hardware.

The emergency firmware adds a **welded relay check**: at every switch OFF it opens the relay for 50 ms and checks that the bus voltage drops. If it does not, it sends ``GBL:RELAY_WELDED`` to the Jetson (which turns the motors off and halts). If this happens: put the robot in a safe position and **disconnect the battery**.

Debug Firmware Commands
~~~~~~~~~~~~~~~~~~~~~~~

With *Test-debug* selected in menuconfig, the GBL is controlled from the serial monitor. The resistor protections (watchdog, cooldown) stay active.

.. list-table::
   :header-rows: 1
   :widths: 15 85

   * - Key
     - Action
   * - ``S``
     - Full pre-charge (Q1 + checks + relay)
   * - ``X``
     - Controlled shutdown
   * - ``s`` / ``0``
     - Immediate power-off
   * - ``P`` / ``p``
     - Q1 on / off (3.5 s watchdog)
   * - ``R`` / ``r``
     - Relay on / off. **No protection:** closing on empty PDBs means full inrush current
   * - ``V``
     - PDB voltages and switch state
   * - ``L``
     - Print the log stored in flash
   * - ``J``
     - Test the Jetson link (**the Jetson really shuts down**)
   * - ``?``
     - Help

Logs and Jetson Service
~~~~~~~~~~~~~~~~~~~~~~~

Every log message goes to the USB console, to a **log file in flash** (a black box that survives resets and power loss, last ~256 KB kept), and live to the **Jetson over the UART**.

A small service on the Jetson saves the live log, fetches the stored log at every Jetson boot, and handles the shutdown request. To install it (files in ``tools/jetson/`` of the firmware):

.. code-block:: bash

   sudo cp tools/jetson/gbl_link.sh /usr/local/bin/ && sudo chmod +x /usr/local/bin/gbl_link.sh
   sudo cp tools/jetson/gbl-link.service /etc/systemd/system/
   sudo systemctl enable --now gbl-link

* Logs on the Jetson: ``/var/log/gbl/gbl.log`` (live) and ``/var/log/gbl/gbl_stored.log`` (GBL black box).
* Serial port: ``GBL_PORT`` in the service file (default ``/dev/ttyTHS0``; check with ``ls /dev/ttyTHS*``). The port must not be used by a serial console (``nvgetty``).

**Voltage calibration:** with the debug firmware, close the line (``S``), press ``V`` and measure the bus with a multimeter. Then set ``gain = V_multimeter / V_read`` for each channel in ``ch_gain[]`` (``components/gbl_hw/gbl_vsens.c``).

----

Known Issue: Pre-charge Fails with the Motors
---------------------------------------------

With the twelve GDS68 motor drivers connected, the pre-charge stalls at about 4.5 V to 6 V. Bench tests on 6S:

.. list-table::
   :header-rows: 1

   * - Load on the bus
     - Pre-charge
   * - Four PDBs only
     - completes
   * - Four PDBs + one motor driver
     - completes
   * - Four PDBs + 12 V buck (Jetson not connected)
     - completes
   * - Four PDBs + one motor driver + 12 V buck
     - stalls
   * - Four PDBs + two motor drivers
     - stalls
   * - Four PDBs + twelve motor drivers
     - stalls at 4.5 V to 6 V

The problem is not the capacitance: it is the **power drawn by the drivers' logic** as soon as the bus voltage rises (about 2 W per driver). Through a 50 Ω resistor, at most V²/4R ≈ 2.9 W can reach the load at 24 V, and 12.7 W at 50.4 V, while twelve drivers need around 25 W. **No resistor value can fix this on the v1 board**, and letting the LM5069 limit the current instead would push Q1 outside its Safe Operating Area. Hence the emergency firmware for now, and the GBL 2.0.

----

Other Known Issues (v1)
-----------------------

* **Relay LED inverted:** LED D19 (with R33) lights up when the relay is **open** and turns off when it is closed. It also draws about 10 mA through the relay coil all the time. If this matters, remove R33.
* **No pull-up on the Q2 gate:** until the ESP32 boots, Q1 can turn on by itself about 0.7 s after power is applied. Next revision: 100 kΩ pull-up from GPIO2 to 3.3 V.
* **Rshort1 must not be fitted (DNP).** With TIMER shorted to GND, Q1 never turns on.
* **The battery voltage is not measured,** only the PDB voltages. So the firmware cannot check the voltage difference across the relay contacts before closing.
* Optional: add a 1 kΩ in series on the power switch wire (GPIO1), as a protection if the wiring touches a higher voltage.

----

GBL 2.0 (In Design)
-------------------

In the GBL 2.0 the 50 Ω resistor is removed and the **LM5069 itself limits the current**: Q1 works as a power-limited current source, which keeps charging even with the drivers' load. The heat now goes into Q1, so Q1 must be a MOSFET rated for **linear mode** (chosen for its Safe Operating Area, not its R\ :sub:`DS(on)`).

Proposed changes (to be confirmed by measuring one GDS68 driver's input current from 0 to 50 V):

.. list-table::
   :header-rows: 1

   * - Part
     - GBL v1
     - GBL 2.0 (proposed)
     - Effect
   * - R\ :sub:`PRE1`
     - 50 Ω wirewound
     - **removed** (copper link)
     - current set by the LM5069
   * - R\ :sub:`SENS1`
     - 20 mΩ
     - 10 mΩ, 1 W
     - current limit 5.5 A
   * - R\ :sub:`PWR1`
     - 150 kΩ
     - 187 kΩ
     - power limit 150 W
   * - C\ :sub:`TIMER1`
     - 1 µF
     - **6.8 µF** (X7R, ≥ 16 V)
     - fault time ≈ 320 ms
   * - Q1
     - STB15810
     - linear-mode MOSFET
     - must handle 55 V / 4.3 A for ≥ 320 ms (SOA at 25 °C)
   * - LM5069
     - -2 (auto-retry)
     - -1 (latch-off)
     - only one fault period on a short

Other planned changes:

* Measure the **battery voltage** (+48VIN), so that the relay closes only when the bus is within about 2 V of the battery.
* **Automatic 6S/12S detection** from the battery voltage (no more soldered resistor or menuconfig option).
* Enable signal for the Jetson buck, turned on only after the relay is closed.
* Footprint for the GBL supply fuse; fix the relay LED; 100 kΩ pull-up on GPIO2.

Once the GBL 2.0 is validated, the emergency firmware is deleted and the production firmware is used again. All the sizing details are in the `GBL documentation <https://github.com/JohnanLuca02/BYTE_Electronics/blob/main/Good_Boy_Limiter/GBL_Documentation/GBL_Documentation.pdf>`_.
