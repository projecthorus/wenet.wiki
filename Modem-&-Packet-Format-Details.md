The Wenet imagery downlink encapsulates [Slow-Scan-Digital-Video](https://github.com/fsphil/ssdv) (SSDV) packets within a layer of LDPC forward error correction and some light framing.

## Packet Framing
Packet framing is as follows:
* Preamble: 16 repeats of 0x55. May not be required, but helps with timing estimation on the demod.
* Unique Word: 0xABCDEF01  Used for packet detection in the demodulator.
* Payload: 256 bytes of arbitrary binary data. Refer below for details.
* Checksum: CRC16-CCITT checksum ('crc-ccitt-false' in crcmod) of the payload, sent little-endian. 
* Parity bits: 516 bits (zero-padded to 65 bytes) of LDPC parity bits, using a r=0.8 Repeat-accumulate code, developed by Bill Cowley, VK5DSP. See [ldpc_enc.c](https://github.com/projecthorus/wenet/blob/master/tx/ldpc_enc.c) for more details.

In Wenet v2 (I2S) mode, the payload, checksum and parity bits are scrambled by XORing each byte with repeats of [this sequence](https://github.com/projecthorus/wenet/blob/master/tx/radio_wrappers.py#L386). In legacy UART mode no scrambling is used, as the start and stop bits provide sufficient transitions for the demodulator's symbol timing estimator.

No interleaving is used. It was decided this was un-necessary due to the very short on-air time of each packet. Robustness to 'swing-fading' (fading from the balloon payload swinging or spinning) would require very long interleaving durations, which were deemed impractical for this system.

## Modulation
* Modulation: 2-FSK
* Baud Rate:
 * Wenet v2 (I2S) Mode: 96 kbaud
 * Legacy UART Mode: Ideally 115.2 kbaud, however thanks to the RPi's UART module it's actually 115177 baud.

### Wenet v2 (I2S) Mode
In Wenet v2 we use the I2S peripheral to generate our modulating bitstream. Each byte is sent MSB first.

### Legacy UART Mode
As we are using the RPi's UART to modulate the radio IC in direct-asynchronous mode, this means we are unfortunately transmitting each byte described below with RS232 framing. This means our byte is actually encoded as: `0 LSB ... MSB 1`, and we have a 20% overhead. This is certainly non-ideal, but did provide a very easy way of building a functional high-speed FSK transmitter.

The theoretical user data rate through the Wenet link (after packet framing and FEC) ends up being approximately 9kB/s.

The demodulator code ([drs232_ldpc](https://github.com/projecthorus/wenet/blob/master/src/drs232_ldpc.c)) handles the 'de-RS232-ing' and performs LDPC decoding. 

## Payload Formats
Wenet packet payloads start with a single byte identifier, followed by 255 bytes of data. If the content to be transmitted is less than 255 bytes, it must be padded out to 255 bytes with 0x55 bytes.

The following packet payload identifiers are used:
* 0x00 - Text Message
* 0x01 - GPS Telemetry
* 0x02 - Orientation Telemetry
* 0x03 - Secondary Payload Telemetry
* 0x04 - Image Telemetry (actually 0x54 is used for this, but very rarely)
* 0x05 - CBOR-format Secondary Payload Telemetry
* 0x55 - SSDV Image Packet, format defined here: https://ukhas.org.uk/guides:ssdv
* 0x56 - Idle packet. Sent when there is nothing in the queue to be downlinked. Contains 255 repeats of 0x56.

The content of the each payload is described in the following sections:

### 0x00 - Text Message Packet
These packets are used for general purpose message downlinks from the airborne payload. In practice, they are used for the sending of arbitrary debug information, for example the current state of the main loop. 
The PacketTX Class provides a transmit_text_message function, which encapsulates an arbitrary string (up to 252 bytes in length) and transmits it.

All multi-byte fields are sent big-endian.

Offset |Length |Data Type |Description |
--------|--------|-----------|-------------|
0 | 1 | uint8 | Packet Type (0x00)
1 | 1 | uint8 | Message Length (length of message content field)
2 | 2 | uint16 | Message ID, incremented with each message sent.
4 | 252 | String | Message content, padded to fill out 256 byte payload with 0x55 bytes


### 0x01 - GPS Telemetry
This packet is used to transmit a snapshot of GNSS data. 
It is expected that these packets will be sent on a regular basis, at least once per second.

All multi-byte fields are sent big-endian.

Offset |Length |Data Type |Description |
--------|--------|-----------|-------------|
0 | 1 | uint8 | Packet Type (0x01)
n | 2 | uint16 | GPS Week Number
n | 4 | uint32 | GPS Time-of-Week in milliseconds
n | 1 | uint8 | GPS Leap Seconds
n | 4 | float32 | Latitude (degrees)
n | 4 | float32 | Longitude (degrees)
n | 4 | float32 | Altitude (metres)
n | 4 | float32 | Ground Speed (kph)
n | 4 | float32 | Ascent/Descent rate (m/s)
n | 1 | uint8 | Number of SVs used in solution
n | 1 | uint8 | GPS Fix State (0 - No fix, 3 = 3D Fix)
n | 1 | uint8 | Dynamic model used in solution (0 = 'Portable', 6 = 'Airborne 1G')
n | 4 | float32 | Radio Temperature (˚C)
n | 4 | float32 | RPi CPU Temperature (˚C)
n | 2 | uint16 | RPi Clock Frequency (MHz)
n | 4 | float32 | RPi Load average (1 min)
n | 4 | float32 | RPi Load average (5 min)
n | 4 | float32 | RPi Load average (15 min)
n | 4 | float32 | RPi Disk usage (%, of partition Wenet is running under)
n | 4 | float32 | Lens Position (Autofocus-enabled cameras only, set to -999 otherwise)
n | 4 | float32 | Sensor Temperature (Only some PiCameras support this, set to -999 otherwise)
n | 4 | float32 | Autofocus Figure-of-merit (Autofocus-enabled cameras only, set to -999 otherwise)



### 0x02 - Orientation Telemetry
SHSSP flight specific packet, refer [here](https://docs.google.com/document/d/12230J1X3r2-IcLVLkeaVmIXqFeo3uheurFakElIaPVo/edit?usp=sharing) for details. Provided live orientation information from a BNO055 orientation sensor.

### 0x03 - Secondary Payload Telemetry
Used to allow downlink of telemetry from other payloads in the main downlink telemetry stream. The Wenet transmitter process listens for secondary payload packets on UDP port 55674, and inserts them into the downlink queue. The source of these packets does not necessarily have to be on the same RPi as the transmitter - one flight had a second payload communicating with the Wenet payload via WiFi to relay packets to the ground.

Some example code to generate and emit secondary payload packets can be [found here](https://github.com/projecthorus/wenet/blob/master/tx/examples/sec_payload_tx_example.py).

All multi-byte fields are sent big-endian.

Offset |Length |Data Type |Description |
--------|--------|-----------|-------------|
0 | 1 | uint8 | Packet Type (0x03)
1 | 1 | uint8 | Secondary Payload ID (0-255)
2 | 254 | uint8* | Message content, zero padded to fill out 256 byte payload.


### 0x04 - Imagery Telemetry
SHSSP flight specific packet, refer [here](https://docs.google.com/document/d/12230J1X3r2-IcLVLkeaVmIXqFeo3uheurFakElIaPVo/edit?usp=sharing) for details. Was used to provide a snapshot of payload position and orientation when an image was captured, to assist with geo-referencing of imagery.

### 0x05 - CBOR Secondary Payload Telemetry
Telemetry from secondary payloads, provided in [CBOR](https://en.wikipedia.org/wiki/CBOR) format. 

Offset |Length |Data Type |Description |
--------|--------|-----------|-------------|
0 | 1 | uint8 | Packet Type (0x05)
1 | 1 | uint8 | Data Length
2 | 254 | uint8* | CBOR packet data, zero padded to fill out 256 byte payload.
