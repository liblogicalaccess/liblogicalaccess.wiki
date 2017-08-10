```c++
// Reader configuration object to store reader provider and reader unit selection.
std::shared_ptr<logicalaccess::ReaderConfiguration> readerConfig(new logicalaccess::ReaderConfiguration());
 
// Set STidSTRReaderProvider by calling the Library Manager which will load the function from the corresponding plug-in
readerConfig->setReaderProvider(logicalaccess::LibraryManager::getInstance()->getReaderProvider("STidSTR"));

// Create the default reader unit then set the listening COM port
readerConfig->setReaderUnit(readerConfig->getReaderProvider()->createReaderUnit());
#ifdef UNIX
 readerConfig->getReaderUnit()->setDataTransport(std::make_shared<logicalaccess::STidSTRDataTransport>("/dev/tty0"));
#else
 readerConfig->getReaderUnit()->setDataTransport(std::make_shared<logicalaccess::STidSTRDataTransport>("COM1"));
#endif

readerConfig->getReaderUnit()->connectToReader();

// DO CARD STUFF HERE
// DO CARD STUFF HERE
// DO CARD STUFF HERE

readerConfig->getReaderUnit()->disconnectFromReader();
```
## Configure your project
Using specific reader functionality means you cannot use the generic abstraction layer / plug-in architecture provided by the core library to achieve your goal.\\
Your project has to include STid STR plug-in headers and link with it directly.

Add the following include to your code file:
```c++
#include <stidstr/stidstrreaderunit.hpp>
```

On Windows, link with ''STidSTRReaders.lib''.\\
On Linux, link with ''libSTidSTRReaders.so''.

## Examples
### STid STR reader configuration
Do these configurations before connecting to the reader.
```c++
std::shared_ptr<logicalaccess::STidSTRReaderUnit> stidru = std::dynamic_pointer_cast<logicalaccess::STidSTRReaderUnit>(readerConfig->getReaderUnit());

if (stidru)
{
    std::shared_ptr<logicalaccess::STidSTRReaderUnitConfiguration> stidruconfig = stidru->getSTidSTRConfiguration();
    // Set the HMAC signature key
    std::shared_ptr<logicalaccess::HMAC1Key> signkey(new logicalaccess::HMAC1Key("aa aa aa aa aa aa aa aa aa aa"));
    stidruconfig->setHMACKey(signkey);
    // And set to use signed communication with the reader
    stidruconfig->setCommunicationMode(logicalaccess::STID_CM_SIGNED);
}
else
{
    std::cout << "The reader is not a STid STR reader." << std::endl;
}
```
### Mifare Classic
See [[mifare-classic-examples]].

### Mifare DESFire
See [[mifare-desfire-examples]].

### Mifare DESFire EV1
See [[mifare-desfire-ev1-examples]].
