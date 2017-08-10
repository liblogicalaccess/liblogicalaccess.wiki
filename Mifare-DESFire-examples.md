Found bellow some code examples on how to use Mifare DESFire chip functionality with this sdk.\\
All examples assume you already have a valid chip object. Please see [[How to Use Liblogicalaccess|How-to-Use-Liblogicalaccess]] first.

## Configure your project
Using specific chip functionality means you cannot use the generic abstraction layer / plug-in architecture provided by the core library to achieve your goal.\\
Your project has to include DESFire plug-in headers and link with it directly.

Add the following include to your code file:
```c++
#include <desfire/desfirechip.hpp>
```

On Windows, link with ''DESFireCards.lib''.\\
On Linux, link with ''libDESFireCards.so''.
## Examples

```c++
std::shared_ptr<logicalaccess::DESFireChip> desfireChip = std::dynamic_pointer_cast<logicalaccess::DESFireChip>(chip);

if (desfireChip)
{
    std::shared_ptr<logicalaccess::DESFireCommands> desfirecmd = chip->getDESFireCommands();
        
    // DO DESFIRE STUFF HERE
    // DO DESFIRE STUFF HERE
    // DO DESFIRE STUFF HERE
}
else
{
    std::cout << "Not a DESFire chip." << std::endl;
}
```
## Read / Write data using the generic way

All chip memory can be addressed on a generic way using Location and Access Information.\\
It is recommended to use this method as it do all required stuff (key loading, authentication, structure check and creation if missing, data alignment ...).

```c++
// The excepted memory tree
std::shared_ptr<logicalaccess::DESFireLocation> dlocation(new logicalaccess::DESFireLocation());
// The Application ID to use
dlocation->aid = 0x000521;
// File 0 into this application
dlocation->file = 0;
// File communication requires encryption
dlocation->securityLevel = logicalaccess::CM_ENCRYPT;
location = dlocation;
 
// Keys to use for authentication
std::shared_ptr<logicalaccess::DESFireAccessInfo> daiToUse(new logicalaccess::DESFireAccessInfo());
daiToUse->masterCardKey->fromString("00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00");
aiToUse = daiToUse;
 
// Change keys with the following ones
std::shared_ptr<logicalaccess::DESFireAccessInfo> daiToWrite(new logicalaccess::DESFireAccessInfo());
daiToWrite->masterCardKey->fromString("ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff");
daiToWrite->masterApplicationKey->fromString("aa aa aa aa aa aa aa aa aa aa aa aa aa aa aa aa");
daiToWrite->readKey->fromString("22 22 22 22 22 22 22 22 22 22 22 22 22 22 22 22");
daiToWrite->readKeyno = 2;
daiToWrite->writeKey->fromString("11 11 11 11 11 11 11 11 11 11 11 11 11 11 11 11");
daiToWrite->writeKeyno = 1;
aiToWrite = daiToWrite;
```

Then see [[read write data on chip|How-to-Use-Liblogicalaccess#readwrite-data-on-the-chip]] to learn how to use it.
## Select an existing application
```c++
desfirecmd->selectApplication(0x000521);
std::cout << "Application 0x000521 selected successfully." << std::endl;
```

Selecting application 0 select the PICC itself.

## Create a new application
```c++
logicalaccess::DESFireKeySettings settings = logicalaccess::KS_DEFAULT;
int maxNbkeys = 3;
desfirecmd->createApplication(0x000521, settings, maxNbkeys);
std::cout << "Application 0x000521 created successfully." << std::endl;
```

You need to be authenticated with the PICC master key, or the chip must be configured to allow application creation without authentication.
## Delete an application
```c++
desfirecmd->deleteApplication(0x000521);
std::cout << "Application 0x000521 deleted successfully." << std::endl;
```

You need to be authenticated with the PICC master key, or the chip must be configured to allow application deletion without authentication.

## Get the list of applications on the chip
```c++
std::vector<int> aids = desfirecmd->getApplicationIDs();
std::cout << "Applications on the chip:" << std::endl;
for (std::vector<int>::const_iterator it = aids.begin(); it != aids.end(); ++it)
{
    std::cout << "\t" << *it << std::endl;
}
```

The chip must be configured to allow application listing without authentication, or you need to be authenticated with the PICC master key.

## Create a new data file
```c++
logicalaccess::DESFireAccessRights accessRights;
accessRights.readAccess = logicalaccess::AR_KEY2;
accessRights.writeAccess = logicalaccess::AR_KEY1;
accessRights.readAndWriteAccess = logicalaccess::AR_KEY1;
accessRights.changeAccess = logicalaccess::AR_KEY1;

// Create a 4-byte data file which required communication encryption
desfirecmd->createStdDataFile(0, logicalaccess::CM_ENCRYPT, accessRights, 4);
std::cout << "Data file 0 created successfully on selected application." << std::endl;
```
You need to be authenticated with the Application master key, or the selected application must be configured to allow file creation without authentication.
## Delete a file
```c++
desfirecmd->deleteFile(0);
std::cout << "File 0 deleted successfully from the selected application." << std::endl;
```
You need to be authenticated with the Application master key, or the selected application must be configured to allow file deletion without authentication.
## Get the list of files on the selected application
```c++
std::vector<int> files = desfirecmd->getFileIDs();
std::cout << "Files on the selected application:" << std::endl;
for (std::vector<int>::const_iterator it = files.begin(); it != files.end(); ++it)
{
    std::cout << "\t" << *it << std::endl;
}
```
The selected application must be configured to allow file listing without authentication, or you need to be authenticated with the Application master key.
## Authenticate
```c++
// Set the current targeted key to the chip profile for further use
std::shared_ptr<logicalaccess::DESFireProfile> dprofile = std::dynamic_pointer_cast<logicalaccess::DESFireProfile>(chip->getProfile());
std::shared_ptr<logicalaccess::DESFireKey> doldkey(new logicalaccess::DESFireKey());
doldkey->fromString("22 22 22 22 22 22 22 22 22 22 22 22 22 22 22 22");
dprofile->setKey(0x000521, 2, doldkey);

desfirecmd->authenticate(2);
std::cout << "Authenticated with key #2 of selected application successfully." << std::endl;
```
## Change a key
```c++
// Set the current targeted key to the chip profile for further use
std::shared_ptr<LOGICALACCESS::DESFireProfile> dprofile = std::dynamic_pointer_cast<LOGICALACCESS::DESFireProfile>(chip->getProfile());
std::shared_ptr<LOGICALACCESS::DESFireKey> doldkey(new LOGICALACCESS::DESFireKey());
doldkey->fromString("22 22 22 22 22 22 22 22 22 22 22 22 22 22 22 22");
dprofile->setKey(0x000521, 2, doldkey);
std::shared_ptr<LOGICALACCESS::DESFireKey> dkey(new LOGICALACCESS::DESFireKey());
dkey->fromString("2b 2b 2b 2b 2b 2b 2b 2b 2b 2b 2b 2b 2b 2b 2b 2b");

// Change the key
desfirecmd->changeKey(2, dkey);
std::cout << "Key #2 of selected application changed." << std::endl;
```