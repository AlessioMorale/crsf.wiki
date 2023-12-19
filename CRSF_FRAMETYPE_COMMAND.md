## Command

Commands are sent using extended `CRSF_FRAMETYPE_COMMAND` (0x32) type packets. The variable-length payload of these packets includes a single byte command type/realm, a single byte (?) command ID, and any data needed for the command.

### Set ReceiverID / ModelID

The ReceiverID is stored on the handset and passed to the transmitter module when a connection to it is established, which **must be** prior to the module establishing a connection to the receiver. This is done using an extended CRSF_FRAMETYPE_COMMAND (0x32) type packet with command realm CRSF (0x10) and command COMMAND_MODEL_SELECT_ID (0x05).

Example: Set ReceiverID to 20 (0x14) `c8 08 32 ee ea 10 05 14 crc`.