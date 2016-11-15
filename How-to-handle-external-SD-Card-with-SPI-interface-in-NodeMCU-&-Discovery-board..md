You can download a SDCARD.py in the below link.
[SDCARD Python Library in Github](https://github.com/micropython/micropython/blob/master/drivers/sdcard/sdcard.py)

Micro Python driver for SD cards using SPI bus.
Requires an SPI bus and a CS pin.  Provides readblocks and writeblocks
methods so the device can be mounted as a filesystem.

Example usage on Discovery board:

    >>> import pyb, sdcard, os
    >>> sd = sdcard.SDCard(pyb.SPI(1), pyb.Pin.board.X5)
    >>> pyb.mount(sd, '/sd2')
    >>> os.listdir('/')

Example usage on NodeMCU:

    >>> import machine, sdcard, os
    >>> sd = sdcard.SDCard(machine.SPI(0), machine.Pin(15))
    >>> os.umount()
    >>> os.VfsFat(sd, "")
    >>> os.listdir()