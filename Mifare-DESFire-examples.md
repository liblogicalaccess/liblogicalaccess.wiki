To read and write data, use `StorageCardService`: see the [DESFire example](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#desfire-ev1-ev2-and-ev3) of the guide. It authenticates, and creates the application and the file if needed.

This page shows the commands of the card, for the EV1 and the later ones. `chip` is the card, [read as in the guide](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#read-the-identifier-of-a-card), and the examples need `using namespace logicalaccess;`.

> **Use a test card.** If you lose its keys, the card can't be used anymore.

## Get the commands

```cpp
#include <logicalaccess/cards/chip.hpp>
#include <logicalaccess/plugins/cards/desfire/desfirechip.hpp>
#include <logicalaccess/plugins/cards/desfire/desfirecommands.hpp>
#include <logicalaccess/plugins/cards/desfire/desfireev1commands.hpp>
#include <logicalaccess/plugins/cards/desfire/desfirecrypto.hpp>
```
```cpp
// The commands of the first DESFire, and the ones added by the EV1.
auto commands    = std::dynamic_pointer_cast<DESFireCommands>(chip->getCommands());
auto ev1Commands = std::dynamic_pointer_cast<DESFireEV1Commands>(chip->getCommands());
if (!commands || !ev1Commands)
    throw std::runtime_error("Not a DESFire EV1 card, or a later one");
```

`DESFireEV2Commands` and `DESFireEV3Commands` have the ones of the later cards.

## Create an application

```cpp
// The application 0 is the card itself. A new card has a DES key, with only zeros.
auto cardKey = std::make_shared<DESFireKey>(
    "00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00");
commands->selectApplication(0);
commands->authenticate(0, cardKey);

// An application with 3 AES keys.
ev1Commands->createApplication(0x000521, KS_DEFAULT, 3, DF_KEY_AES);
```

## Create a file

```cpp
// The keys of a new application contain only zeros.
auto key = std::make_shared<DESFireKey>(
    "00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00");
key->setKeyType(DF_KEY_AES);

commands->selectApplication(0x000521);
commands->authenticate(0, key);

// Read with the key 2, write with the key 1.
DESFireAccessRights rights;
rights.readAccess         = AR_KEY2;
rights.writeAccess        = AR_KEY1;
rights.readAndWriteAccess = AR_KEY1;
rights.changeAccess       = AR_KEY0;

// The file 0, of 16 bytes, encrypted.
commands->createStdDataFile(0, CM_ENCRYPT, rights, 16);
```

## Read and write a file

```cpp
commands->authenticate(1, key);
commands->writeData(0, 0, ByteVector(16, 0x42), CM_ENCRYPT);

commands->authenticate(2, key);
const ByteVector data = commands->readData(0, 0, 16, CM_ENCRYPT);
```

## Change a key

```cpp
auto newKey = std::make_shared<DESFireKey>(
    "22 22 22 22 22 22 22 22 22 22 22 22 22 22 22 22");
newKey->setKeyType(DF_KEY_AES);

// By default, the key 0 of the application changes the other ones.
commands->authenticate(0, key);

// The current value of the key 2 is also needed.
auto crypto = std::dynamic_pointer_cast<DESFireChip>(chip)->getCrypto();
crypto->setKey(0x000521, 0, 2, key);
commands->changeKey(2, newKey);
```

## List and delete

```cpp
commands->deleteFile(0);
for (const auto file : commands->getFileIDs())
    std::cout << "File " << int(file) << std::endl;

commands->selectApplication(0);
commands->authenticate(0, cardKey);
for (const auto aid : commands->getApplicationIDs())
    std::cout << "Application " << aid << std::endl;
commands->deleteApplication(0x000521);
```
