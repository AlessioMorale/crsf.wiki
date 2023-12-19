### Flight Mode (0x21)

Telemetry Item

* char[] Flight Mode - Not a null-terminated string in this case, the entire payload of the packet is the string. Max length 15 characters.
  * e.g. ACRO sent as `41 43 52 4F`