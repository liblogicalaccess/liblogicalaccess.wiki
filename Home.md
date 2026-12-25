**LibLogicalAccess** is an open source **C++** library to use RFID and NFC cards, on Windows and Linux. It is also available for **C#**.

It is one level above the reader drivers: it gives the commands of the cards, and services that work the same way whatever the card and the reader are.

## Documentation

The guides are in the repository, with the code:

* [Getting started](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md): add the library to a project, read and write cards
* [Building](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/building.md): requirements, commands and options
* [Key storage](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/key-storage.md): keep the keys in a SAM, an HSM (PKCS#11) or a TPM
* [API reference](https://liblogicalaccess.com/doc/master/html/index.html)

This wiki completes them:

* [[Supported hardware|Supported-hardware]]
* [[How the plugins work|How-it-work---Why-so-many-plugins]], and [[the main classes|Abstraction-layer-description]]
* [[More C++ examples|How-to-Use-Liblogicalaccess]]: saved configurations, your own plugin
* Cards: [[Mifare Classic|Mifare-Classic-examples]], [[Mifare DESFire|Mifare-DESFire-examples]], [[Mifare SAM|MIFARE-SAM-AV1-AV2-examples]], [[HID Prox|HID-Prox-examples]], [[HID iClass|HID-iClass-examples]]
* Readers: [[HID Omnikey|HID-Omnikey-readers-(PC-SC)-examples]], [[OSDP|OSDP-v2-examples]], [[libnfc|NFC-Reader]]
* [[Use the library in C#|Use-this-RFID-library-in-DotNet-(C#)]]
* [[Frequent questions|Frequent-issues-and-questions]]

## Common questions

#### Is it free?
Yes. The library is open source, under the LGPL: you have to respect the terms of this license.

Some manufacturers don't allow their technology to be open source. The support of HID iClass is then in a [[separate plugin|Private-plugins]].

#### What is the difference with libnfc?
[libnfc](https://github.com/nfc-tools/libnfc) communicates with NFC readers. LibLogicalAccess is a layer above, and is not limited to NFC. It can be compared to [libfreefare](https://github.com/nfc-tools/libfreefare). A [[plugin|NFC-Reader]] uses libnfc as a reader.

#### What is the difference with OpenSC?
[OpenSC](https://github.com/OpenSC/OpenSC) makes smart cards available through PKCS#11. LibLogicalAccess doesn't: it only uses PKCS#11 to [keep its keys in a token](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/key-storage.md#pkcs11-key-storage), such as an HSM.

#### Why that name?
It means "Library for Logical Access", which was its first use. The project was created in 2005 at ISLOG.
