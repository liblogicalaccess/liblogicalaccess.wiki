What can be done depends on the card and on the reader. Some only give the identifier of the card.

## Readers

| Plugin | Readers |
|---|---|
| `PCSC` | All the PC/SC readers |
| `OSDP` | OSDP readers, on a serial port |
| `STidSTR` | STid readers, with the SSCP protocol |
| `Elatec` | Elatec readers |
| `Deister` | Deister readers, such as the RDL5 |
| `Gunnebo` | Gunnebo readers, such as the 3.25 desktop reader |
| `OK5553` | OK5553 readers |
| `RFIDeas` | RF IDeas readers, such as the pcProx 82 series. Windows only. |
| `Keyboard` | Readers that act as a keyboard. Windows only. |
| `LibUSB` | USB devices, with libusb. Not built by default. |

Any PC/SC reader can be used, but its commands to access the memory of the cards can be different. These ones were used with the library: HID Omnikey (5x21, 6x21, 5x25, 5x27), SpringCard Prox'N'Roll, ACS ACR122 and ACR1222L, Identiv/SCM (SDI010, SCL011, SCL3711, CLOUD 4700 F), Cherry ST-1200, Sony RC-S380, Feitian R502.

## Cards

*Storage* means that the memory can be used with `StorageCardService`. The other cards only have their identifier, or their own commands.

| Card | Frequency | Storage |
|---|---|---|
| MIFARE Classic | 13.56 MHz | Yes |
| MIFARE Plus (partial) | 13.56 MHz | Yes |
| MIFARE Ultralight, Ultralight C, Ultralight EV1 | 13.56 MHz | Yes |
| MIFARE DESFire, DESFire EV1, EV2, EV3 | 13.56 MHz | Yes |
| MIFARE DUOX | 13.56 MHz | Yes |
| MIFARE SAM AV1, AV2, AV3 | Contact | |
| NTAG21x | 13.56 MHz | Yes |
| FeliCa, FeliCa Lite, Lite-S | 13.56 MHz | Yes |
| ISO 15693, ICODE 2, Tag-it, ST25, LRI 512, my-d | 13.56 MHz | Yes |
| ISO 7816, CPS3, TWIC, electronic passports | Contact, 13.56 MHz | Yes |
| Topaz | 13.56 MHz | Yes |
| HID Seos | 13.56 MHz | |
| YubiKey | 13.56 MHz | |
| LEGIC Prime | 13.56 MHz | |
| SmartFrame | 13.56 MHz | |
| EM4135 | 13.56 MHz | |
| EM4102 | 125 kHz | |
| HID Prox | 125 kHz | |
| Indala | 125 kHz | |

HID iClass needs a [[separate plugin|Private-plugins]].
