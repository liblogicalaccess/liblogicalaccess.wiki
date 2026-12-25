> The support of HID iClass is in a [[separate plugin, which is not open source|Private-plugins]]. These examples were not checked with its current version.

Below are some code examples on how to use HID iClass chip functionality with this sdk.  
All examples assume you already have a valid chip object. Please see [Getting started](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#read-the-identifier-of-a-card) first.

## Configure your project
Using specific chip functionality means you cannot use the generic abstraction layer / plug-in architecture provided by the core library to achieve your goal.  
Your project has to include HID iClass plug-in headers and link with it directly.

Add the following include to your code file:
```c++
#include <iclass/hidiclasschip.hpp>
```

On Windows, link with ''iClassCards.lib''.  
On Linux, link with ''libiClassCards.so''.
## Examples

```c++
std::shared_ptr<logicalaccess::HIDiClassChip> iclassChip = std::dynamic_pointer_cast<logicalaccess::HIDiClassChip>(chip);

if (iclassChip)
{
    std::shared_ptr<logicalaccess::HIDiClassCardProvider> iclasscp = iclassChip->getHIDiClassCardProvider();
    if (iclasscp)
    {
        std::shared_ptr<logicalaccess::PicoPassCommands> iclasscmd = iclasscp->getHIDiClassCommands();
        
        // DO HID ICLASS STUFF HERE
        // DO HID ICLASS STUFF HERE
        // DO HID ICLASS STUFF HERE
    }
    else
    {
        std::cout << "The HID iClass chip doesn't have any card provider associated. Does the reader support it?" << std::endl;
    }
}
else
{
    std::cout << "Not a HID iClass chip." << std::endl;
}
```
## Read / Write data using the generic way

All chip memory can be addressed on a generic way using Location and Access Information.  
It is recommended to use this method as it do all required stuff (key loading, authentication, data alignment ...).

```c++
std::shared_ptr<logicalaccess::HIDiClassLocation> ilocation(new logicalaccess::HIDiClassLocation());
ilocation->book = 0;
ilocation->page = 1;
ilocation->zoneArea = logicalaccess::KT_KEY_KD;
ilocation->block = 7;
location = ilocation;
 
// Key to use for area authentication
std::shared_ptr<logicalaccess::HIDiClassAccessInfo> iaiToUse;
// HID iClass has secret default keys different per area
// Do net set the keys to use and the library will use the default one according to the targeted area
aiToUse = iaiToUse;
 
// Change the area key with the following key
std::shared_ptr<logicalaccess::HIDiClassAccessInfo> iaiToWrite(new logicalaccess::HIDiClassAccessInfo());
iaiToWrite->zoneAreaKey->fromString("aa aa aa aa aa aa aa aa");
aiToWrite = iaiToWrite;
```

Then use them with `StorageCardService`: see [read and write data](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#read-and-write-data).
## Read the access control identifier
See [access control formats](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#access-control-formats) for an example with Wiegand 26 (H10301) format.

## Write an access control identifier
Only HID Global and there internal solutions are allowed to encode HID iClass chips.
## Get the full PACS bits
To do so you have to link directly with the HID iClass plug-in as describe on the top of this page.

```c++
#include <iclass/hidiclassaccesscontrolcardservice.hpp>
```
```c++
std::shared_ptr<logicalaccess::HIDiClassAccessControlCardService> iclassacService = std::dynamic_pointer_cast<logicalaccess::HIDiClassAccessControlCardService>(acService);

if (iclassacService)
{
    std::vector<unsigned char> pacsBits = iclassacService->getPACSBits();
    std::cout << "PACS Bits is " << pacsBits.size() << " bytes long." << std::endl;
}
```
## Select a page area
```c++
if (iclasscmd->selectPage(chip->getCardType(), 0, 1, logicalaccess::KT_KEY_KD, false))
{
    std::cout << "Area KD, page 1, book 0 selected successfully." << std::endl;
}
else
{
    std::cout << "Cannot select area KD, page 1, book 0." << std::endl;
}
```