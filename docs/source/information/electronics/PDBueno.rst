PDBueno (Power Distribution Board)
==================================

The **PDBueno** distributes the battery power to the motors. BYTE has **four PDBuenos, one per leg**, and each one powers the **three GIM8108-8 motors** of its leg (with their GDS68 drivers).

* **Design files:** `PDBueno/ <https://github.com/JohnanLuca02/BYTE_Electronics/tree/main/PDBueno>`_ (KiCad, originally designed in EasyEDA)
* **Schematic:** `PDBueno.pdf <https://github.com/JohnanLuca02/BYTE_Electronics/blob/main/PDBueno/PDBueno.pdf>`_

----

Role in the Robot
-----------------

Each PDBueno is connected as follows (see the :doc:`power scheme <../Electronics>`):

.. list-table::
   :header-rows: 1
   :widths: 25 25 50

   * - Connection
     - Wire
     - Notes
   * - Main power (XT90)
     - 10 AWG
     - from the bus bars, after the 100 A contactor
   * - Pre-charge input
     - 14 AWG
     - from the :doc:`GBL <GBL>`, charges the capacitors before the contactor closes
   * - Voltage sensing output
     - 20 AWG
     - to the GBL, which checks that every PDB is charging
   * - Motors 1–3 (XT30)
     - 14 AWG
     - one leg: Hip, Shoulder, Knee

**Two XT90 inputs in series.** The upper XT90 sits between +44V4 and the net 22V2, the lower one between 22V2 and GND. In the robot only one supply feeds the board and the other XT90 is bridged, so the net 22V2 is the **full bus voltage**. The voltage sensing connector measures 22V2 against GND, so it sees up to 50.4 V on 12S, not half of it.

**Capacitors.** Each PDBueno has six 330 µF electrolytic capacitors between +44V4 and GND (1.98 mF per board, 7.92 mF for the four boards). This is the load the GBL has to pre-charge.

**Bleed resistors.** Four 47 kΩ resistors in parallel (11.75 kΩ) discharge the capacitors when the power is off. They draw about 4.3 mA per board at 50 V.

----

Original Requirements (Test Setup, Spring 2026)
-----------------------------------------------

**The first goal of this board was to interface with 3 GIM8108-8 motors for the TEST SETUP.**

.. image:: /assets/byte_research/new_pdbueno.jpeg
   :width: 800px

|

Requirements
~~~~~~~~~~~~

 * Power 3x GIM8108-8 motors with GDS68 Driver with 2E68
 * Power a Jetson Orin Nano Super Developer Kit

    * A buck converter such as the `Matek 12S Pro BEC`_ should be present on the board for this. Include a TVS diode to protect from transient voltage spikes

.. _Matek 12S Pro BEC: https://www.lacameraembarquee.fr/pdb-bec-led-fpv/14460-bec-matek-12s-pro-9-55v-vers-5812v-5a.html

 * Wire in series 2x6S LiPo batteries

    * This is to obtain 44.4V and fall withing acceptable voltage to power the motors
    * One of the two batteries can be shorted in order to only use a single 6S battery

 * Include Test Points to be able to measure the volatages in the battery

    * Test points shall be spaced far enough to each other

 * The board shall have 2 layers

.. note::

   In the full robot, the Jetson is powered by a separate 12 V buck after the main contactor (see the power scheme), not by a BEC on the PDBueno.

Routing Considerations
~~~~~~~~~~~~~~~~~~~~~~

 * The motors have a peak current of 25 A. Therefore according to `IPC-2152`_, a copper thickness of 2oz with a 37 mm trace width should be use (considering the standard 10 degrees rise). Prefer a copper pour to traces.

.. _IPC-2152: https://designertools.app.protoexpress.com/?appid=TWCCCAL&data=ONsTAS5bIR5nFHqIuoQIEqpeYI6FNtC1kNPK9gKk14INuL5nZePBvOxvbHPnk5%20cnHE%20LdwaQf3NPMrsZsHzKD%20%2FM7rjI1AL7TaRuIf%20k%2FaLF5w5yX8NdWEca2p4jr%2Fqd%2F3jiCq2vt109mcdP9itFqb25bcJfU80I08FAEkspybHJoOJbTfc%2FCoK4ZEe1vozrLfjq9Dfs2X42lXYJUnGyJi%20eJFcIvDOZINfUJtZF81UttQPqGh3kPEVQTVWItcA67vr3TNP%20WeEN22%20bXT7AER4Z2z2hsmst3QN4FxVwxvTJQoSn0PzSIu7GDixipPk0cwhm3SBk3Vu9L4HLMaXYQ%3D%3D&q=Mon%20Mar%2009%2013:29:49%20PDT%202026

 * The battery shall be connected to the board using 14 AWG wire. 14 AWG is rated for 32 A continuous current and can handle a peak of 75 A for a few seconds. The wire should be kept short.
 * The battery shall be connected with an XT90 connector
 * The motors shall be wired with a 16 AWG wire. 16 AWG wire is rated for 18A which is well over the continuous 7A current of the motors
 * The motors shall be connected to the PCBueno with an XT30 connector

.. note::

   In the full robot the gauges are larger: 10 AWG from the bus bars to each PDBueno and 14 AWG to the motors (see the power scheme).

*The final version of the board:*

Front view:

.. image:: /assets/byte_research/PDBueno_front.png
   :width: 500px
   :align: center

|

Back view:

.. image:: /assets/byte_research/PDBueno_back.png
   :width: 500px
   :align: center

|

Original Wiring Concept
~~~~~~~~~~~~~~~~~~~~~~~

This was the first wiring idea for the whole robot, before the GBL existed. It has been **replaced by the power scheme** on the :doc:`Electronics <../Electronics>` page and is kept here only for reference.

.. image:: /assets/byte_research/System_Wiring.png
   :width: 800px
   :align: center
