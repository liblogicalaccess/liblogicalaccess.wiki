HID Omnikey readers are PC/SC readers: use them as in [Getting started](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#read-the-identifier-of-a-card), without anything specific.

## Settings of the xx21 readers

These settings are only for the 5x21 and 6x21 readers. The example needs `using namespace logicalaccess;`.

```cpp
#include <logicalaccess/dynlibrary/librarymanager.hpp>
#include <logicalaccess/plugins/readers/pcsc/readers/omnikeyxx21readerunit.hpp>
#include <logicalaccess/plugins/readers/pcsc/readers/omnikeyxx21readerunitconfiguration.hpp>
```
```cpp
auto provider = LibraryManager::getInstance()->getReaderProvider("PCSC");
for (const auto &reader : provider->getReaderList())
{
    if (auto omnikey = std::dynamic_pointer_cast<OmnikeyXX21ReaderUnit>(reader))
        omnikey->getOmnikeyXX21Configuration()->setUseSecureMode(false);
}
```
