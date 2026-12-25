To read and write data, use `StorageCardService`: see the [Mifare Classic example](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#mifare-classic) of the guide. It loads the keys, authenticates and changes the access bits for you.

This page shows the commands of the card. `chip` is the card, [read as in the guide](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#read-the-identifier-of-a-card), and the examples need `using namespace logicalaccess;`.

> **Use a test card.**

```cpp
#include <logicalaccess/cards/chip.hpp>
#include <logicalaccess/plugins/cards/mifare/mifarecommands.hpp>
#include <logicalaccess/plugins/cards/mifare/mifarekey.hpp>
```
```cpp
auto commands = std::dynamic_pointer_cast<MifareCommands>(chip->getCommands());
if (!commands)
    throw std::runtime_error("Not a Mifare Classic card");

// Load the key A in the slot 0 of the reader. This is the default key of the card.
auto key = std::make_shared<MifareKey>("ff ff ff ff ff ff");
commands->loadKey(0, KT_KEY_A, key);

// The block 4 is the first one of the sector 1.
commands->authenticate(4, 0, KT_KEY_A);

commands->updateBinary(4, ByteVector(16, 0x42));
const ByteVector data = commands->readBinary(4, 16);
```

The last block of each sector holds its keys and access bits: a wrong value makes the sector unusable.
