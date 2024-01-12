## Channels Packets

RC channels data going from the handset to the transmitter module, and going from the receiver to the flight controller use the same packet type: `CRSF_FRAMETYPE_RC_CHANNELS_PACKED` (0x16). The data is just 16x channels packed to 11 bits (LSB-first, little endian). `[sync] 0x18 0x16 [channel00:11] [channel01:11] ... [channel15:11] [crc8]`. Depending on the endianness of your platform, this struct may work to encode/decode the channels data:

```c
typedef struct crsf_channels_s
{
    unsigned ch0 : 11;
    unsigned ch1 : 11;
    unsigned ch2 : 11;
    unsigned ch3 : 11;
    unsigned ch4 : 11;
    unsigned ch5 : 11;
    unsigned ch6 : 11;
    unsigned ch7 : 11;
    unsigned ch8 : 11;
    unsigned ch9 : 11;
    unsigned ch10 : 11;
    unsigned ch11 : 11;
    unsigned ch12 : 11;
    unsigned ch13 : 11;
    unsigned ch14 : 11;
    unsigned ch15 : 11;
} __attribute__((packed)) crsf_channels_t;
```

The values are CRSF channel values (0-1984). CRSF 172 represents 988us, CRSF 992 represents 1500us, and CRSF 1811 represents 2012us. Example: All channels set to 1500us (992) `c8 18 16 e0 03 1f f8 c0 07 3e f0 81 0f 7c e0 03 1f f8 c0 07 3e f0 4d 7c e2 26`

### Notes

* OpenTX/EdgeTX sends the channels packet starting with 0xEE instead of 0xC8, this has been incorrect since the first CRSF implementation and should be fixed.
