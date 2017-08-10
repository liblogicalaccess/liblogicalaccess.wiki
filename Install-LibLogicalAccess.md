## General note

The library is available on Windows and Linux operating systems.

Be aware about the following dependencies:
  * [openssl](http://www.openssl.org/): cryptographic library
  * [boost](http://www.boost.org/): cross-platform C++ extension library

The “Basic” sample is a good example on how to use this library (includes, link …). You should get the dependencies and configure the project directories to build it correctly.


## Debian/Ubuntu Installation

LibLogicalAccess have is own Debian/Ubuntu repository for x86/AMD64 and provide stable release and snapshot.

OS | Version | Master | Develop
--- | --- | --- | ---
Debian | Jessie | stable | unstable
Ubuntu | Xenial| xenial| xenial-backports

Add the repository:
```shell
sudo apt-get install curl
echo "deb http://debian.islog.com/ ${REPOSITORY_NAME} main" | sudo tee -a /etc/apt/sources.list.d/liblogicalaccess.list
sudo curl http://debian.islog.com/debian-islog-com-keyring.key | sudo apt-key add -
sudo apt-get update
```

If you only want to run a application that use liblogicalaccess, you will only need to install **liblogicalaccess** package.
```shell
sudo apt-get install liblogicalaccess
```

In case that you want to developpe with liblogicalaccess, you will have to install the package **liblogicalaccess-dev** (it containe the headers of the libraries).
```shell
sudo apt-get install liblogicalaccess-dev
```

Example of building an application who link with logicalaccess:
```shell
g++ main.cpp -llogicalaccess -std=c++11 -DUNIX
```

If you want to debug your application you will need the **liblogicalaccess-dbg** package that contains all the libraries symbols.
```shell
sudo apt-get install liblogicalaccess-dbg
```
If you don't know yet how to debug in linux, I redirect you to the [documentation of GNU Project Debugger](https://www.gnu.org/software/gdb/documentation/).

You are also able to download manually the [release](http://debian.islog.com/release/) and [snapshot](http://debian.islog.com/snapshot/).

## Windows Installation

Every dependency is available on a [Maven repository provided by ISLOG](http://artifacts.islog.com/repository/releases-external) or could be downloaded separately from their author.
On Windows the library depends also on [Microsoft Visual C++ 2013 Runtime](https://www.microsoft.com/en-US/download/details.aspx?id=40784) and [Microsoft Visual C++ 2010 SP1](https://www.microsoft.com/en-us/download/details.aspx?id=8328).

Be aware about the following additional reader dependencies on Windows:
  * [pcproxapi](http://www.rfideas.com/): RFIDeas readers API

//TODO : explain includes and links with an example//

## See also

[[LibLogicalAccess Private|Private-plugins]] for closed source plug-ins.