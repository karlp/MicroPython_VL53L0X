MicroPython VL53L0X
===================

MicroPython driver for the ST VL53L0X time of flight distance sensor, with asyncio support
and threshold interrupts.

.. code-block:: python

    import asyncio
    import machine
    import vl53l0x

    async def main():
        i2c = machine.I2C(0, scl=machine.Pin(22), sda=machine.Pin(21), freq=400000)
        tof = vl53l0x.VL53L0X(i2c)
        while True:
            print(await tof.read(), "mm")

    asyncio.run(main())

What's different in this fork
=============================

This is a fork of `kapetan/MicroPython_VL53L0X <https://github.com/kapetan/MicroPython_VL53L0X>`_,
and existing code should work unchanged. It adds:

* ``await read()`` and ``latest()``, so reading the sensor doesn't hold up other tasks
* Interrupts on the GPIO1 pin when something is closer or further than a threshold

Install
=======

It's a single file. Copy it to your board:

.. code-block:: shell

    mpremote cp vl53l0x.py :

``read()`` needs MicroPython 1.21 or newer. This fork has been tested on an ESP32.

Reading the range
=================

All ranges are in millimeters.

+-------------------+-------------------------------------------------------------------+
| ``await read()``  | Waits for a new measurement, while other tasks keep running.      |
+-------------------+-------------------------------------------------------------------+
| ``latest()``      | Returns the most recent measurement immediately, or ``None`` if   |
|                   | there isn't one yet. Continuous mode only.                        |
+-------------------+-------------------------------------------------------------------+
| ``read_sync()``   | The same as ``read()``, but blocks everything while it waits.     |
|                   | For code that doesn't use asyncio.                                |
+-------------------+-------------------------------------------------------------------+

Everything except ``read()`` is a normal function, so it all works with or without asyncio.
Code written for the original library can keep using the blocking ``range`` property.

By default, the sensor only measures when you ask it to. In continuous mode it keeps
measuring by itself, with less overhead per reading:

.. code-block:: python

    tof.start_continuous()       # as fast as possible
    # tof.start_continuous(100)  # or, wait 100ms between measurements
    print(await tof.read())      # the next measurement
    print(tof.latest())          # the newest one, right now
    tof.stop_continuous()

If nothing is in range, you'll get a value around 8190.

Speed or accuracy
=================

A measurement takes about 33ms by default. Allow it more time for better accuracy, or less
for faster readings. The minimum is 20ms. Set this before starting continuous mode:

.. code-block:: python

    tof.measurement_timing_budget = 200000  # microseconds

To avoid waiting forever if the sensor stops responding, set a timeout. Reads will
then raise ``RuntimeError``:

.. code-block:: python

    tof = vl53l0x.VL53L0X(i2c, io_timeout_ms=1000)

Interrupts
==========

Connect the sensor's GPIO1 pin, and it can wake you up when something is in range. No
polling needed. Without asyncio, set a variable in the handler instead of a flag, and check
it in your main loop:

.. code-block:: python

    import asyncio
    import machine
    import vl53l0x

    async def main():
        flag = asyncio.ThreadSafeFlag()
        # Whichever pin the sensor's GPIO1 is connected to
        gpio1 = machine.Pin(17, machine.Pin.IN, machine.Pin.PULL_UP)
        gpio1.irq(trigger=machine.Pin.IRQ_FALLING, handler=lambda pin: flag.set())

        i2c = machine.I2C(0, scl=machine.Pin(22), sda=machine.Pin(21), freq=400000)
        tof = vl53l0x.VL53L0X(i2c)
        tof.set_thresholds(200, 400)
        tof.set_gpio_config(vl53l0x.GpioConfig.CROSSED_LOW)
        flag.clear()  # setting up the sensor can trigger the pin
        tof.start_continuous()

        while True:
            await flag.wait()
            print("Something at {0}mm".format(tof.latest()))

    asyncio.run(main())

The pin is active low by default. For active high, use
``set_gpio_config(mode, polarity_high=True)``, and ``IRQ_RISING``.

The modes are ``MEASURE_READY``, ``CROSSED_LOW`` (closer than the low threshold),
``CROSSED_HIGH`` (further than the high threshold), ``CROSSED_OUT`` (either) and ``OFF``.

* Reading the range releases the pin, so you'll get another interrupt for each new
  measurement that's still past the threshold.
* With ``MEASURE_READY``, all reads wait for a new measurement in continuous mode. In the
  other modes the sensor has no flag for that, so ``range`` returns the latest one, and
  ``read()`` and ``read_sync()`` wait long enough for a new one to finish.
* Set the mode and thresholds before ``start_continuous()``. To change them, stop and start
  again.
* Ranges above 254mm need a patch, see below.
* With ``MEASURE_READY``, use either ``read()`` or ``latest()``, not both at once.
  ``latest()`` takes the "new measurement" flag that ``read()`` is waiting for.

Interrupts above 254mm
----------------------

The sensor can't reliably compare ranges above 254mm by itself. ST documents this in
`UM2039 <https://www.st.com/resource/en/user_manual/dm00279088.pdf>`_, section 6.8. One of
their employees `explains <https://community.st.com/imaging-sensors-49/gpio-use-of-vl53l0x-66666>`__
that the threshold was "programmed as a byte not an integer", and that anything above that
`needs a software patch <https://community.st.com/mems-sensors-48/vl53l0x-2ma-current-consumption-when-gpio1-interrupt-is-configured-66490>`__.

``start_continuous()`` loads that patch when it's needed: for ``CROSSED_HIGH``,
``CROSSED_OUT``, and for ``CROSSED_LOW`` with a threshold above 255mm. These are the same
cases as in ST's own driver. ``stop_continuous()`` turns it off again. It has some downsides:

* Starting blocks for longer, as it's another 145 register writes.
* Ranges read about 12mm shorter (measured on one sensor, at 15cm and 55cm).
* According to ST, the sensor can't use its low power mode with the patch.
* It's only for continuous mode. For single measurements, the limit is always 254mm.

To avoid the patch, use ``MEASURE_READY`` and compare the range yourself.

Examples
========

* `vl53l0x_asyncio.py <examples/vl53l0x_asyncio.py>`_: read the range while other tasks run
* `vl53l0x_asyncio_interrupt.py <examples/vl53l0x_asyncio_interrupt.py>`_: sleep until something is close
* `vl53l0x_interrupt.py <examples/vl53l0x_interrupt.py>`_: the same, without asyncio
* `vl53l0x_simpletest.py <examples/vl53l0x_simpletest.py>`_: the original library's blocking example

Build
=====

Build **.mpy** files locally:

.. code-block:: shell

    make virtual
    $(make virtual-activate)
    make requirements-install
    make build

Credits
=======

Based on `Adafruit CircuitPython VL53L0X <https://github.com/adafruit/Adafruit_CircuitPython_VL53L0X>`_
by Tony DiCola, which was adapted from `Pololu's Arduino library <https://github.com/pololu/vl53l0x-arduino>`_.
Ported to MicroPython by Mirza Kapetanovic. MIT licensed.
