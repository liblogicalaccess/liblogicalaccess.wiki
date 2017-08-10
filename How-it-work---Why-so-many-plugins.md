LibLogicalAccess provide the possibilty to only embed the necessary plugins.
Every Reader and Cards are plugins/dynamic library. The LibraryManager use specific "PluginFolders" from "liblogicalaccess.config" to get them.

The core ask the DynamicLibrary what kind of Readers plugins are availables and their providers.
The provider selected (Normally the one for your hardware), create a ReaderUnit.
At his turn, the ReaderUnit are going to get from DynamicLibrary the cards available and create the specific card type from the ATR.

![](https://github.com/islog/liblogicalaccess/wiki/workflow-plugins.png)

Be careful: Some plugins are linked with other plugins. So you may have to add several plugins to make it work.