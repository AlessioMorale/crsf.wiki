## Packet Format
All packets are in the CRSF format `[dest] [len] [type] [payload] [crc8]` with a maximum total size of 64 bytes.
### DEST
Destination address or "sync" byte
* Going to the transmitter module, CRSF_ADDRESS_CRSF_TRANSMITTER (0xEE)
* Going to the handset, CRSF_ADDRESS_RADIO_TRANSMITTER (0xEA)
* Going to the flight controller, CRSF_ADDRESS_FLIGHT_CONTROLLER (0xC8)
* Going to the receiver (from FC), CRSF_ADDRESS_CRSF_RECEIVER (0xEC)

### LEN
Length of bytes that follow, including type, payload, and CRC (PayloadLength+2). Overall packet length is PayloadLength+4 (dest, len, type, crc), or LEN+2 (dest, len).

### TYPE
CRSF_FRAMETYPE. Examples:
* CRSF_FRAMETYPE_LINK_STATISTICS = 0x14
* CRSF_FRAMETYPE_RC_CHANNELS_PACKED = 0x16
* CRSF_FRAMETYPE_DEVICE_PING = 0x28
* CRSF_FRAMETYPE_DEVICE_INFO = 0x29
* CRSF_FRAMETYPE_PARAMETER_SETTINGS_ENTRY = 0x2B
* CRSF_FRAMETYPE_PARAMETER_READ = 0x2C
* CRSF_FRAMETYPE_PARAMETER_WRITE = 0x2D
* CRSF_FRAMETYPE_COMMAND = 0x32

### PAYLOAD
Data specific to the frame type. Maximum of 60 bytes.

### CRC
CRC8 using poly 0xD5, includes all bytes from type (buffer[2]) to end of payload.

## Extended Packet Format
To support tunneling of packets through the CRSF protocol to remote endpoints, there is an extended packet format, which includes an additional
extended dest and source as part of the payload. In this case, the LEN field is actually PayloadLength+4, as the first two bytes are the
extended dest and source. `[dest] [len] [type] [[ext dest] [ext src] [payload]] [crc8]`

I _believe_ any CRSF_FRAMETYPE 0x28 or higher uses Extended Packet Format. The dest for all extended packets _might_ always be 0xc8.

