The support of each reader and card is in a plugin: a shared library, loaded at runtime. You only distribute the ones that you need.

1. `LibraryManager` looks for the plugins in the [plugin folders](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#settings-and-logs).
2. You ask it for a `ReaderProvider`, such as `PCSC`. It comes from the plugin of these readers.
3. The provider creates a `ReaderUnit`: a reader.
4. When a card is inserted, the reader finds its type, and creates the `Chip` from the plugin of this card.

[[workflow-plugins.png]]

Some plugins need other ones. For instance, the PC/SC one needs the ISO 7816 one, and the ones of several cards.

To write one, see [[Write your own plugin|How-to-Use-Liblogicalaccess#write-your-own-plugin]].
