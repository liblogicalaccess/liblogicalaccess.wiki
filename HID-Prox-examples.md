A HID Prox card only gives an access control number. To read it, use `AccessControlCardService`: see [access control formats](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#access-control-formats) in the guide. The most common format is Wiegand 26, also called H10301.

HID Prox cards can't be written with this library.

## Get all the bits

If you don't know the format of the card, get its raw bits. `chip` is the card, [read as in the guide](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#read-the-identifier-of-a-card), and the example needs `using namespace logicalaccess;`.

```cpp
#include <logicalaccess/cards/chip.hpp>
#include <logicalaccess/bufferhelper.hpp>
#include <logicalaccess/plugins/cards/prox/proxaccesscontrolcardservice.hpp>
```
```cpp
auto service = std::dynamic_pointer_cast<ProxAccessControlCardService>(
    chip->getService(CST_ACCESS_CONTROL));
if (service)
    std::cout << BufferHelper::getHex(service->getPACSBits()) << std::endl;
```
