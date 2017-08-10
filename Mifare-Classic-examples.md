
Found bellow some code examples on how to use Mifare Classic chip functionality with this sdk in C++. For C#, Delphi or other language examples, please see the [[Component Object Model|Install-LibLogicalAccess#component-object-model]] chapter.
For the corresponding APDU examples, please go [[mifare-classic-apdu|to this page]].

All examples assume you already have a valid chip object. Please see [[How to Use Liblogicalaccess|How-to-Use-Liblogicalaccess]] first.
## Configure your project
Using specific chip functionality means you cannot use the generic abstraction layer / plug-in architecture provided by the core library to achieve your goal.
Your project has to include Mifare plug-in headers and link with it directly.

Add the following include to your code file:
```c++
#include <logicalaccess/plugins/cards/mifare/mifarechip.hpp>
```

On Windows, link with ''MifareCards.lib''.
On Linux, link with ''libMifareCards.so''.
## Examples

```c++
std::shared_ptr<logicalaccess::MifareChip> mifareChip = std::dynamic_pointer_cast<logicalaccess::MifareChip>(chip);

if (mifareChip)
{
    std::shared_ptr<logicalaccess::MifareCommands> mifarecmd = mifareChip->getMifareCommands();
        
    // DO MIFARE STUFF HERE
    // DO MIFARE STUFF HERE
    // DO MIFARE STUFF HERE
}
else
{
    std::cout << "Not a Mifare chip." << std::endl;
}
```
## Read / Write data using the generic way

All chip memory can be addressed on a generic way using Location and Access Information.
It is recommended to use this method as it do all required stuff (key loading, authentication, data alignment ...).

```c++
// We want to write data on sector 1.
std::shared_ptr<logicalaccess::MifareLocation> mlocation(new logicalaccess::MifareLocation());
mlocation->sector = 1;
mlocation->block = 0;
location = mlocation;
 
// Key to use for sector authentication
std::shared_ptr<logicalaccess::MifareAccessInfo> maiToUse(new logicalaccess::MifareAccessInfo());
maiToUse->keyA->fromString("ff ff ff ff ff ff");      // Default key 
aiToUse = maiToUse;
 
// Change the sector key with the following key
std::shared_ptr<logicalaccess::MifareAccessInfo> maiToWrite(new logicalaccess::MifareAccessInfo());
maiToWrite->keyA->fromString("aa aa aa aa aa aa");
maiToWrite->keyB->fromString("bb bb bb bb bb bb");
maiToWrite->sab.setAReadBWriteConfiguration(); // Configure the sector access bits 
aiToWrite = maiToWrite;
```

Then see [[read write data on chip|How-to-Use-Liblogicalaccess#readwrite-data-on-the-chip]] to learn how to use it.
## Load key
```c++
std::shared_ptr<logicalaccess::MifareKey> mkey(new logicalaccess::MifareKey());
mkey->fromString("ff ff ff ff ff ff");

mifarecmd->loadKey(0x01, mkey, logicalaccess::KT_KEY_A);
```
## Authenticate
```c++
if (mifarecmd->authenticate(4, 0x01, logicalaccess::KT_KEY_A))
{
    std::cout << "Authenticated on block 4 with Key A successfully." << std::endl;
}
else
{
    std::cout << "Cannot authenticate." << std::endl;
}
```
## Write binary

```c++
unsigned char data[16];
memset(data, 0x00, sizeof(data));
data[0] = 0x11;       // Doomy value 
data[15] = 0xff;      // Doomy value 

size_t wlen = mifarecmd->writeBinary(4, data, sizeof(data));
std::cout << "Successfully wrote " << wlen << " bytes to block 4." << std::endl;
```
## Read binary
```c++
unsigned char data[16];
memset(data, 0x00, sizeof(data));
 
size_t rlen = mifarecmd->readBinary(4, sizeof(data), data, sizeof(data));
std::cout << "Successfully read " << rlen << " bytes from block 4." << std::endl;
```