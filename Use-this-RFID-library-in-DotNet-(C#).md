#### License and download
LibLogicalAccessNet component is automatically generated from [liblogicalaccess-swig](https://github.com/liblogicalaccess/liblogicalaccess-swig) project.
You can use the public Nuget Package [LibLogicalAccessNetCE](https://www.nuget.org/packages/LibLogicalAccessNetCE) or rebuild it by yourself.

#### Examples

##### Initialize a reader connection
The first step you do for any operation is to initialize the reader communication.
```c#
// Explicitly use the PC/SC Reader Provider.
var readerProvider = PCSCReaderProvider.createInstance();

// Create the default reader unit. On PC/SC, we will listen on all readers.
var readerUnit = readerProvider.createReaderUnit();

if (readerUnit.connectToReader())
{
    // DO CARD STUFF HERE
    // DO CARD STUFF HERE
    // DO CARD STUFF HERE
    
    readerUnit.disconnectFromReader();
}
```

##### Communicate with a chip
Once connected to the reader, we want to communicate with the chip. We wait a card insertion on the reader, get the associated chip object and we are ready to send command to it.
```c#
Console.WriteLine("Waiting 15 seconds for a card insertion...");
if (readerUnit.waitInsertion(15000))
{                       
    if (readerUnit.connect())
    {
        Console.WriteLine("Card inserted on reader '{0}.'", readerUnit.getConnectedName());

        var chip = readerUnit.getSingleChip();
        Console.WriteLine("Card type: {0}", chip.Type);
        Console.WriteLine("Card unique manufacturer number: {0}", readerUnit.getNumber(chip));

        // DO CHIP COMMAND HERE
        // DO CHIP COMMAND HERE
        // DO CHIP COMMAND HERE

        readerUnit.disconnect();
    }

    Console.WriteLine("Logical automatic card removal in 15 seconds...");
    if (!readerUnit.waitRemoval(15000))
    {
        Console.WriteLine("Card removal forced."); 
    }

    Console.WriteLine("Card removed.");
}
else
{
    Console.WriteLine("No card inserted.");
}
```

##### Encode Wiegand 37 on Mifare Classic card
```c#
if (chip is IMifareChip)
{
    var location = new MifareLocation();
    location.Sector = 1;

    var aiToUse = new MifareAccessInfo();
    var aiToWrite = new MifareAccessInfo();
    aiToWrite.KeyA.Value = "A0 A1 A2 A3 A4 A5";
    aiToWrite.KeyB.Value = "B0 B1 B2 B3 B4 B5";

    Wiegand37WithFacilityFormat format = new Wiegand37WithFacilityFormat();
    format.FacilityCode = 100;
    format.Uid = 1234;

    var acService = chip.CardProvider.getService(CardServiceType.CST_ACCESS_CONTROL) as AccessControlCardService;
    if (acService.WriteFormat(format, location, aiToUse, aiToWrite))
    {
        Console.WriteLine("Format wrote successfully.");
    }
    else
    {
        Console.WriteLine("Error: Cannot write the format.");
    }
}
```

##### Create a new application on Mifare DESFire EV1 card
```c#
if (chip is DESFireChip)
{
    var cmd = chip.Commands;
    if (cmd is DESFireEV1Commands)
    {
        var ev1cmd = cmd as DESFireEV1Commands;
        ev1cmd.createApplication(0x000521, DESFireKeySettings.KS_DEFAULT, 3);
    }
}
```

##### Read / Write data using the generic way
```c#
// The excepted memory tree
var location = new DESFireLocation();
// The Application ID to use
location.aid = 0x000521;
// File 0 into this application
location.File = 0;
// File communication requires encryption
location.SecurityLevel = CardBehavior.CM_ENCRYPT;
 
// Keys to use for authentication
var aiToUse = new DESFireAccessInfo();
aiToUse.MasterCardKey.Value = "00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00";
 
// Change keys with the following ones
var aiToWrite = new DESFireAccessInfo();
aiToWrite.MasterCardKey.Value = "ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff ff";
aiToWrite.MasterApplicationKey.Value = "aa aa aa aa aa aa aa aa aa aa aa aa aa aa aa aa";
aiToWrite.ReadKey.Value = "22 22 22 22 22 22 22 22 22 22 22 22 22 22 22 22";
aiToWrite.ReadKeyno = 2;
aiToWrite.WriteKey.Value = "11 11 11 11 11 11 11 11 11 11 11 11 11 11 11 11";
aiToWrite.WriteKeyno = 1;

// Get the card storage service
var storage = (StorageCardService)chip.getService(CardServiceType.CST_STORAGE);

// Data to write
byte[] writedata = new byte[10];
writedata[0] = 0x11;       // Doomy value 
writedata[9] = 0xff;       // Doomy value

// Write data on the specified location with the specified key
storage.writeData(location, aiToUse, aiToWrite, writedata, writedata.Length, CardBehavior.CB_DEFAULT);
 
// We read the data on the same location. Remember, the key is now changed.
var readdata = storage.readData(location, aiToWrite, 10, CardBehavior.CB_DEFAULT);
```