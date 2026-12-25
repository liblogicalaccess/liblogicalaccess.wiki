A MIFARE SAM (Secure Access Module) is a secure component, usually in the format of a SIM card. It keeps the keys, and does the cryptography of the cards: the keys never have to be in the computer.

A key can't be read from the SAM: keep a copy of it in a safe place.

The library supports the SAM AV1, AV2 and AV3, in a PC/SC reader. To use one, see [SAM key storage](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/key-storage.md#sam-key-storage) in the repository.

Complete examples are in the samples. Use a test SAM and a test card: some of them erase the card, or replace keys.

* [basic_desfire_sam.cpp](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/samples/basic/basic_desfire_sam.cpp): use a DESFire card with the keys of a SAM
* [basic_samkeyentry.cpp](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/samples/basic/basic_samkeyentry.cpp): read the key entries of a SAM
* [basic_sam_pki.cpp](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/samples/basic/basic_sam_pki.cpp): use RSA and ECC keys in a SAM AV3
