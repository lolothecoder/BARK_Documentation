Electronics
===========

This page gives an overview of BYTE's electronics: which boards exist, how they are wired together, and what state each one is in. Each board has its own page (see the list at the bottom).

All the design files (schematics, PCBs, BOMs, firmware, LaTeX reports) are in the `BYTE_Electronics repo`_. Every board folder has a PDF export of its schematic, so you can look at a design without installing KiCad or Altium.

.. _BYTE_Electronics repo: https://github.com/JohnanLuca02/BYTE_Electronics

.. danger::

   **Do not power the robot at 48 V (12S or 13S) for now.** The GBL v1 on the robot runs a temporary emergency firmware that closes the main relay on a partly charged bus. This is acceptable at 6S, but at 12S the relay contacts can weld, and then the robot can only be switched off by unplugging the battery. Use a single 6S pack until the GBL 2.0 is installed. See :doc:`electronics/GBL`.

----

The Boards
----------

.. list-table::
   :header-rows: 1
   :widths: 18 42 12 28

   * - Board
     - Role
     - Tool
     - Status (November 2026)
   * - :doc:`GBL <electronics/GBL>` (Good Boy Limiter)
     - Main power switch between the battery and the PDBs. Pre-charges the PDB capacitors, then closes the main relay. ESP32-S3.
     - KiCad
     - v1 on the robot, **6S only**, emergency firmware. GBL 2.0 in design.
   * - :doc:`SPIne <electronics/SPIne>`
     - Link between the Jetson Orin Nano and the 12 motors: four CAN buses, one per leg (USB or SPI to CAN, STM32F072).
     - Altium
     - v1.0: **USB mode validated**, SPI mode not tested yet.
   * - :doc:`Rib <electronics/Rib>`
     - Plugs on the SPIne. Breaks out the remaining Jetson signals (I2C, UART, I2S, GPIO) to sensor connectors, with ESD protection.
     - Altium
     - v1.0 ordered, not tested yet.
   * - :doc:`PDBueno <electronics/PDBueno>`
     - Power distribution board: one per leg, powers 3 motors.
     - KiCad
     - 4 boards on the robot.

----

How the Boards Fit Together
---------------------------

.. code-block:: text

   Battery ──► 100 A contactor (driven by the GBL) ──► bus bars ──► 4× PDBueno ──► 12 motors (GIM8108-8)
      │                                                    │
      └──► GBL: pre-charge of the PDBs before the          └──► 12 V buck ──► Jetson Orin Nano
           contactor closes, PDB voltage sensing                                   │
                                                                  ┌── USB / 40-pin ribbon ┘
                                                                  ▼
                                                     SPIne (4× CAN, one per leg)
                                                     Rib (I2C / UART / I2S / GPIO) on top of the SPIne

The **power path** goes through a 100 A contactor. Before closing it, the GBL charges the PDB capacitors slowly through its own pre-charge line, so that the contactor does not close on empty capacitors (that would draw thousands of amperes and weld the contacts).

The **data path** goes from the Jetson to the SPIne, which creates one CAN bus per leg. The GBL also talks to the Jetson over a UART, to shut it down cleanly before cutting the power.

----

Power Scheme
------------

The full system wiring (cable gauges, connectors, fuses, CAN buses) is in `BYTE_Power_Scheme.pdf`_, one sheet per board. Click the image to open the PDF.

.. _BYTE_Power_Scheme.pdf: https://github.com/JohnanLuca02/BYTE_Electronics/blob/main/BYTE_Power_Scheme/BYTE_Power_Scheme.pdf

.. image:: /assets/electronics/power_scheme.png
   :width: 600px
   :align: center
   :target: https://github.com/JohnanLuca02/BYTE_Electronics/blob/main/BYTE_Power_Scheme/BYTE_Power_Scheme.pdf

|

**Wiring rules from the scheme:**

* Battery to contactor: **8 AWG**. Bus bars to each PDB (XT90): **10 AWG**.
* GBL to each PDB (pre-charge line): **14 AWG**. GBL to each PDB voltage sensing input: **20 AWG**.
* PDB to motors: **14 AWG**.
* The 12 V output of the Jetson buck goes through a **5 A fuse** (F1).
* The emergency stop (S1) is in series with the contactor coil. The power switch (S2) goes to the GBL (GPIO1, through a 1 kΩ resistor).
* **CAN order on each leg: Hip → Shoulder → Knee.** Enable the internal 120 Ω termination **only on the Knee** motor (the last one on the bus).
* SPIne to Jetson: 40-pin flat ribbon cable, 2.54 mm, IDC F/F, straight-through, 15 cm long. **Red stripe = pin 1 on both ends. Check the orientation before powering up.**
* The Rib plugs directly on top of the SPIne (no cable).

.. warning::

   The main battery fuse is **missing** on the current robot. A bolt-down fuse rated for at least 58 V DC must be added on the positive battery lead, for example Littelfuse MIDI 70V HP or MEGA 70V HP, 100 A, with a 2500 A interrupting rating at 70 V DC. Fuses rated 32 V, or 58 V fuses with only a 1000 A interrupting rating, are **not** suitable for a 12S LiPo. The 14 AWG wire that feeds the GBL is taken before the contactor and needs its own small inline fuse (5 A).

The single-leg test bench has its own scheme: `BYTE-Test Leg_Power_Scheme.pdf`_.

.. _BYTE-Test Leg_Power_Scheme.pdf: https://github.com/JohnanLuca02/BYTE_Electronics/blob/main/BYTE_TestLeg_Power_Scheme/BYTE-Test%20Leg_Power_Scheme.pdf

----

Batteries
---------

The robot runs either on one 6S LiPo (bring-up, **the only allowed setup for now**) or on two identical 6S LiPo packs in series (12S).

.. list-table::
   :header-rows: 1

   * - Condition
     - Per cell
     - 6S
     - 12S
   * - Fully charged
     - 4.20 V
     - 25.2 V
     - 50.4 V
   * - Nominal
     - 3.70 V
     - 22.2 V
     - 44.4 V
   * - Recommended stop under load
     - 3.50 V
     - 21.0 V
     - 42.0 V
   * - Absolute minimum
     - 3.20 V
     - 19.2 V
     - 38.4 V

**Rules for two 6S packs in series** (the packs have no internal protection):

* Use identical packs, with similar age and cycle count, both fully charged before connecting them.
* Open the series link to charge. Balance-charge each pack separately as a 6S pack.
* Do not take any power from the mid-point between the two packs.
* Put one cell alarm per pack on its balance connector. The balance connector of the upper pack sits 25 V to 50 V above ground: never connect it to the same non-isolated measuring device as the lower pack.
* When switching from 6S to 12S, select 12S in the GBL firmware configuration and reflash (see :doc:`electronics/GBL`).

----

Working on the Electronics Repo
-------------------------------

* **One folder per board, with everything inside it.** Libraries are local to the project. Never use global library tables or absolute paths.
* **Export a PDF** of the schematic next to the project every time you change it.
* **Released = frozen.** The files sent to the fab go in ``Releases/<version>/`` and are never modified afterwards. ``Manufacturing/`` holds the latest outputs.
* **Commit messages:** in English, `Conventional Commits <https://www.conventionalcommits.org/>`_ with the board as scope, e.g. ``feat(gbl): ...``, ``docs(spine): ...``, ``fix(pdbueno): ...``.
* **Tools:** KiCad 9 (GBL, PDBueno, power schemes), Altium Designer (SPIne, Rib), ESP-IDF v5.5 (GBL firmware), LTspice (GBL pre-charge simulation), LaTeX (board reports).

To add an LCSC part to a KiCad board:

.. code-block:: bash

   easyeda2kicad --full --lcsc_id <LCSC CODE> --output <Board>/Libraries/LCSC_Library/easyeda2kicad

----

Board Pages
-----------

.. toctree::
   :maxdepth: 1

   electronics/GBL
   electronics/SPIne
   electronics/Rib
   electronics/PDBueno
