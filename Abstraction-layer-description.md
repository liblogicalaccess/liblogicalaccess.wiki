# Reader abstraction

#### ReaderProvider
The reader provider define the reader technology to use and own the context. It provides access to its underlying reader units.
For example PC/SC readers have their own reader provider, STid readers their own...

#### ReaderUnit
The reader unit target a specific reader on a reader provider.
On PC/SC it's the reader instance, on STid readers for example it refers to the COM port.
The empty reader unit is a special one which when selected try to autodetect the real reader instance. 

#### ReaderCommunication
Some readers need to be explicitly asked for collision management or ISO support. Reader units which require this behavior implement derived interface from ReaderCommunication. Currently this is more a 'flag' as there is no generic behavior on it.

#### LEDBuzzerDisplay
Few readers support LED and Buzzer control. Readers which provide this capability own a LEDBuzzerDisplay instance.

#### LCDDisplay
Few readers support LCD display and control. Readers which provide this capability own a LCDDisplay instance.

#### ReaderUnitConfiguration
Dedicated reader configuration for a reader unit.

#### ReaderConfiguration
Container for a ReaderProvider and a ReaderUnit instance. This class is not specialized.


# Chip abstraction

#### Chip
Represent a chip object currently inserted on the reader. Provides getters to other chip's layer.

#### Profile
'Profile' like 'usage profile'. It separates specific chip use from generic features. Only few chips provide a Profile as it only has meaning on at least secure memory chips (HID iClass, Mifare...), and most of the time it is only used as a key container.


#### Commands
Low level interface to chip functionality.

#### Location
Define where to perform a CardProvider action.

#### AccessInfo
Define access information to perform a CardProvider action.

#### Key
Use for chip authentication and other cryptography operations. Inherited to add chip specific checks (length, ...).

#### KeyStorage
Indicate where is stored key value (computer memory, reader memory, ...).

#### ReaderCardAdapter

Reader protocol adapter for chip commands. Allow to use a chip implementation on several reader technologies, adapting commands at run time.

#### DataTransport

Transport layer to the reader (RS232, TCP ...). Can be use to access a RS232 reader over TCP/IP using a RS232<=>TCP converter for example.
# Service abstraction

#### CardService

Provide specific chip customization for an application service (storage, access control, NFC Tag, ...).