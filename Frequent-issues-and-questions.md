See also [common problems](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#common-problems) in the guide: plugins not found, PC/SC errors, missing services, wrong type of card.

#### How to get logs?
Set `enabled` to `true` in the `log` section of [liblogicalaccess.config](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/liblogicalaccess.config): see [settings and logs](https://github.com/liblogicalaccess/liblogicalaccess/blob/develop/documentations/getting-started.md#settings-and-logs). The file is `liblogicalaccess.log`, next to the library on Windows, and in the current folder on Linux.

The logs can contain keys and personal data: check them before you publish them.

#### RF IDeas readers don't work
They only work on Windows, and need `pcProxAPI.dll` next to the library.

#### I don't always get the identifier with a keyboard reader
These readers only work on Windows. To use them from a Windows service, the library starts a process in the session of the active user, to receive what the reader types.

* The program needs enough privileges to do it.
* An antivirus can block it.
* A session must be open: these readers can't be used to log on to Windows.

#### I only get the identifier of the card, not its memory
Some cards have no memory, and some readers don't give access to it: see [[supported hardware|Supported-hardware]].

#### I built the library, but HID iClass doesn't work
It needs a [[separate plugin|Private-plugins]], which is not open source.

#### Does it support contact smart cards?
Yes, with a PC/SC reader and ISO 7816 commands. But the library is mainly for contactless cards.
