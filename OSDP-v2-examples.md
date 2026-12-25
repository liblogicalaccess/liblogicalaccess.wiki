OSDP readers are on a serial port. The examples need `using namespace logicalaccess;`.

```cpp
#include <logicalaccess/dynlibrary/librarymanager.hpp>
#include <logicalaccess/cards/aes128key.hpp>
#include <logicalaccess/readerproviders/serialportxml.hpp>
#include <logicalaccess/readerproviders/serialportdatatransport.hpp>
#include <logicalaccess/plugins/readers/osdp/osdpreaderunit.hpp>
#include <logicalaccess/plugins/readers/osdp/osdpreaderunitconfiguration.hpp>
```
```cpp
auto provider = LibraryManager::getInstance()->getReaderProvider("OSDP");
auto reader   = provider->createReaderUnit();

// On Linux, something like /dev/ttyUSB0.
auto transport =
    std::dynamic_pointer_cast<SerialPortDataTransport>(reader->getDataTransport());
transport->setSerialPort(std::make_shared<SerialPortXml>("COM6"));

auto configuration =
    std::dynamic_pointer_cast<OSDPReaderUnitConfiguration>(reader->getConfiguration());
configuration->setRS485Address(0);
// The key of the reader. Without it, the default ones are used.
configuration->setSCBKKey(
    std::make_shared<AES128Key>("00 11 22 33 44 55 66 77 88 99 aa bb cc dd ee ff"));

if (reader->connectToReader())
{
    // Use the reader here.
    reader->disconnectFromReader();
}
```

Then wait for a card and use it as in [Getting started](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#read-the-identifier-of-a-card).
