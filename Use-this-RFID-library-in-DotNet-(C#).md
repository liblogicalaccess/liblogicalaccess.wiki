Use the NuGet package [LibLogicalAccessNetCE](https://www.nuget.org/packages/LibLogicalAccessNetCE), or build [liblogicalaccess-swig](https://github.com/liblogicalaccess/liblogicalaccess-swig).

The classes are the ones of the C++ library, with the same names: [Getting started](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md) and the [API reference](https://liblogicalaccess.com/doc/master/html/index.html) also apply.

```c#
using System;
using System.Linq;
using LibLogicalAccess;
using LibLogicalAccess.Card;
using LibLogicalAccess.Reader;
```

## Read the identifier of a card

```c#
var provider = LibraryManager.getInstance().getReaderProvider("PCSC");

// Uses all the PC/SC readers.
var reader = provider.createReaderUnit();
if (!reader.connectToReader())
    throw new Exception("Cannot connect to the reader");

Console.WriteLine("Waiting 15 seconds for a card...");
if (reader.waitInsertion(15000) && reader.connect())
{
    var chip = reader.getSingleChip();
    Console.WriteLine("Card type: " + chip.getCardType());
    Console.WriteLine("Identifier: " + BitConverter.ToString(reader.getNumber(chip).ToArray()));

    // Use the card here.

    reader.disconnect();
}
reader.disconnectFromReader();
```

## Read and write data

> **Use a test card.** These examples change its keys. If you lose them, the card can't be used anymore.

### Mifare Classic

```c#
var location = new MifareLocation { sector = 1, block = 0 };

// The current keys.
var currentKeys = new MifareAccessInfo();
currentKeys.keyA.fromString("ff ff ff ff ff ff");
currentKeys.keyB.fromString("ff ff ff ff ff ff");

// The new ones: the key A can only read, the key B can also write.
var newKeys = new MifareAccessInfo();
newKeys.keyA.fromString("a0 a1 a2 a3 a4 a5");
newKeys.keyB.fromString("b0 b1 b2 b3 b4 b5");
newKeys.sab.setAReadBWriteConfiguration();

var storage = (StorageCardService)chip.getService(CardServiceType.CST_STORAGE);
var data = new ByteVector(Enumerable.Repeat((byte)0x42, 16));
storage.writeData(location, currentKeys, newKeys, data, CardBehavior.CB_DEFAULT);

var read = storage.readData(location, newKeys, 16, CardBehavior.CB_DEFAULT);
Console.WriteLine("Data: " + BitConverter.ToString(read.ToArray()));
```

### DESFire EV1, EV2 and EV3

With new keys, `writeData()` creates the application and the file if they don't exist.

```c#
var location = new DESFireEV1Location
{
    aid = 0x000521,
    file = 0,
    securityLevel = EncryptionMode.CM_ENCRYPT,
    useEV1 = true,
    cryptoMethod = DESFireKeyType.DF_KEY_AES
};

// The current keys: the default ones, as nothing is set.
var currentKeys = new DESFireAccessInfo();

// The keys of the new application.
var newKeys = new DESFireAccessInfo();
newKeys.masterApplicationKey.fromString("aa aa aa aa aa aa aa aa aa aa aa aa aa aa aa aa");
newKeys.masterApplicationKey.setKeyType(DESFireKeyType.DF_KEY_AES);
newKeys.writeKeyno = 1;
newKeys.writeKey.fromString("11 11 11 11 11 11 11 11 11 11 11 11 11 11 11 11");
newKeys.writeKey.setKeyType(DESFireKeyType.DF_KEY_AES);
newKeys.readKeyno = 2;
newKeys.readKey.fromString("22 22 22 22 22 22 22 22 22 22 22 22 22 22 22 22");
newKeys.readKey.setKeyType(DESFireKeyType.DF_KEY_AES);

var storage = (StorageCardService)chip.getService(CardServiceType.CST_STORAGE);
var data = new ByteVector(Enumerable.Repeat((byte)0x42, 16));
storage.writeData(location, currentKeys, newKeys, data, CardBehavior.CB_DEFAULT);

var read = storage.readData(location, newKeys, 16, CardBehavior.CB_DEFAULT);
Console.WriteLine("Data: " + BitConverter.ToString(read.ToArray()));
```

## Use the commands of a card

With a PC/SC reader, the commands of a DESFire EV1, EV2 or EV3 are in `DESFireEV1ISO7816Commands`:

```c#
if (chip.getCommands() is DESFireEV1ISO7816Commands commands)
{
    Console.WriteLine("Free memory: " + commands.getFreeMem() + " bytes");

    // The application 0 is the card itself.
    commands.selectApplication(0);
    foreach (var aid in commands.getApplicationIDs())
        Console.WriteLine("Application " + aid);
}
```

## Access control formats

This example is for a Mifare Classic:

```c#
var location = new MifareLocation { sector = 2, block = 0 };

var keys = new MifareAccessInfo();
keys.keyA.fromString("ff ff ff ff ff ff");
keys.keyB.fromString("ff ff ff ff ff ff");

var format = new Wiegand26Format();
format.setFacilityCode(50);
format.setUid(1000);

var service = (AccessControlCardService)chip.getService(CardServiceType.CST_ACCESS_CONTROL);
// Without new keys, the current ones are kept.
service.writeFormat(format, location, keys, null);

if (service.readFormat(new Wiegand26Format(), location, keys) is Wiegand26Format read)
    Console.WriteLine("Facility code " + read.getFacilityCode() + ", number " + read.getUid());
```
