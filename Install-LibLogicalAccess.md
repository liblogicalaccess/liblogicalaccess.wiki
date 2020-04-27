## General note

The library is available on Windows and Linux operating systems and uses [conan](https://conan.io/) to manage its dependencies .

Be aware about the following dependencies:
  * [openssl](http://www.openssl.org/): cryptographic library
  * [boost](http://www.boost.org/): cross-platform C++ extension library

The “Basic” sample is a good example on how to use this library (includes, link …). You should get the dependencies and configure the project directories to build it correctly.


## Debian/Ubuntu Installation

Install conan using pip:

```shell
sudo apt-get install pip
pip install conan
```

Clone the repository and install the library using these commands:

```shell
git clone https://github.com/islog/liblogicalaccess.git
cd liblogicalaccess
mkdir build ; cd build ; conan install .. ; conan create ..
```
If this doesn't work it is probably because the dependencies of the library are not built.
To build them use "conan create .. --build Name"
example for boost:

```shell
conan create .. --build boost
```

## Windows Installation

Every dependency is available on a [Maven repository provided by ISLOG](http://artifacts.islog.com/repository/releases-external) or could be downloaded separately from their author.
On Windows the library depends also on [Microsoft Visual C++ 2013 Runtime](https://www.microsoft.com/en-US/download/details.aspx?id=40784) and [Microsoft Visual C++ 2010 SP1](https://www.microsoft.com/en-us/download/details.aspx?id=8328).

Be aware about the following additional reader dependencies on Windows:
  * [pcproxapi](http://www.rfideas.com/): RFIDeas readers API

//TODO : explain includes and links with an example//

## See also

[[LibLogicalAccess Private|Private-plugins]] for closed source plug-ins.