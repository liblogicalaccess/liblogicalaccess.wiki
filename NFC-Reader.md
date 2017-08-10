You need liblogicalaccess-libnfc as a plugin. The repository for this project is at https://github.com/islog/liblogicalaccess-libnfc

The logicalaccess libnfc plugin relies on [libnfc](https://github.com/nfc-tools/libnfc). 

*On Linux*: It should work out of the box.

*On Windows*: libnfc uses libusb. The default USB driver wont work. You need to install a tool, [zadig](http://zadig.akeo.ie/) to patch the USB driver for the device.