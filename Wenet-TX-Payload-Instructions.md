This page documents the steps required to set up a Raspberry Pi (2A, Zero, ZeroW) as a Wenet transmitter. These instructions assume that you already have a Raspbian installation set up on a Raspberry Pi, and have SSH access to it.

## Required Hardware
The Wenet codebase currently supports using either a HopeRF RFM22B or a HopeRF [RFM98W](http://www.hoperf.com/upload/rf/RFM95_96_97_98W.pdf) radio module as the FSK modulator. The RFM22B is now obsolete, so the RFM98W option is probably better. 

UpuTronics sells a suitable RFM98W Raspberry Pi shield, with shield sizes suitable for a [RPi2 Model A](https://store.uputronics.com/index.php?route=product/product&path=61&product_id=68), and a [Pi Zero/W](https://store.uputronics.com/index.php?route=product/product&path=61&product_id=99).  

In both cases, the shield must be modified with the addition of a single wire, connecting the DIO2 pin (GPIO2 on the RFM98W) to the TXD pin (pin 8) on the Raspberry Pi's header. 

![RFM98W Shield Modifications](https://github.com/projecthorus/wenet/raw/master/doc/rfm98w_shield_mods.jpg)

The above image shows how this can be implemented on one of the UpuTronics shields. A length of re-work wire is used to join the two pins, and is held down with silicone.