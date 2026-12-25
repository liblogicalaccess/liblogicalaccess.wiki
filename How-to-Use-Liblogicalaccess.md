To begin, see [Getting started](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md) in the repository. It shows how to [read the identifier of a card](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#read-the-identifier-of-a-card), [read and write its memory](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#read-and-write-data), [use its commands](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#use-the-commands-of-a-card) and [use access control formats](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#access-control-formats).

This page has other examples. They need `using namespace logicalaccess;`.

## List the memory of a card

```cpp
#include <logicalaccess/cards/chip.hpp>
#include <logicalaccess/cards/locationnode.hpp>
```
```cpp
for (const auto &node : chip->getRootLocationNode()->getChildrens())
{
    std::cout << node->getName() << ": " << node->getLength() * node->getUnit() << " bytes"
              << std::endl;

    // Where to read or write this data, for StorageCardService.
    std::shared_ptr<Location> location = node->getLocation();
}
```

## Use a saved configuration

`ReaderFormatComposite` holds a reader, and the format to read on each type of card. It can be saved as XML with `serialize()`, then loaded:

```cpp
#include <logicalaccess/cards/chip.hpp>
#include <logicalaccess/services/accesscontrol/readerformatcomposite.hpp>
#include <logicalaccess/services/accesscontrol/formats/format.hpp>
#include <logicalaccess/services/accesscontrol/formats/customformat/numberdatafield.hpp>
#include <logicalaccess/services/accesscontrol/formats/customformat/stringdatafield.hpp>
```
```cpp
// xml is the content of the file.
auto configuration = std::make_shared<ReaderFormatComposite>();
std::static_pointer_cast<XmlSerializable>(configuration)->unSerialize(xml, "");

auto reader  = configuration->getReaderConfiguration()->getReaderUnit();
auto formats = configuration->getCardsFormatComposite();
formats->setReaderUnit(reader);

reader->connectToReader();
if (reader->waitInsertion(15000) && reader->connect())
{
    if (auto format = formats->readFormat())
    {
        for (const auto &field : format->getFieldList())
        {
            if (auto number = std::dynamic_pointer_cast<NumberDataField>(field))
                std::cout << number->getName() << ": " << number->getValue() << std::endl;
            else if (auto text = std::dynamic_pointer_cast<StringDataField>(field))
                std::cout << text->getName() << ": " << text->getValue() << std::endl;
        }
    }
    reader->disconnect();
}
reader->disconnectFromReader();
```

## Write your own plugin

A plugin is a shared library, in one of the [plugin folders](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#settings-and-logs). The end of its name, in lowercase, tells what it contains:

| Name | Content |
|---|---|
| `*readers.dll`, `*readers.so` | Readers |
| `*cards.dll`, `*cards.so` | Cards |
| `*unified.dll`, `*unified.so` | Both |

It exports these C functions:

* `getLibraryName`: the name of the plugin.
* `getReaderInfoAt`, `getChipInfoAt`: the list of its readers, or of its cards.
* `get<Name>Reader`, `get<Name>Chip`: creates the reader provider or the card called `<Name>`. `getReaderProvider("Foo")` calls `getFooReader`.

The easiest is to start from an existing one: the [OK5553 readers](https://github.com/liblogicalaccess/liblogicalaccess/tree/develop/plugins/logicalaccess/plugins/readers/ok5553) or the [FeliCa cards](https://github.com/liblogicalaccess/liblogicalaccess/tree/develop/plugins/logicalaccess/plugins/cards/felica). These functions are in their `libraryentry.cpp`.
