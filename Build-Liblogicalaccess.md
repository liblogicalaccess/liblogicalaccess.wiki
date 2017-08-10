## General note

The library is available on Windows and Linux operating systems.

We use [cmake](http://www.cmake.org/) as built system.
If you want to choose the type of build (**Release** or **Debug**).
You will have to add at cmake this option:
(Remember to delete CMakeCache.txt if you already have launch a cmake)
```shell
cmake -DCMAKE_BUILD_TYPE=[Release/Debug] -DCMAKE_INSTALL_PREFIX=./install
```
This will build all the libraries and move them all to "./install". Otherwise by default the CMakeLists is in Debug.

Be aware about the following dependencies:
  * [openssl](http://www.openssl.org/): cryptographic library
  * [boost](http://www.boost.org/): cross-platform C++ extension library

The “Basic” sample is a good example on how to use this library (includes, link …). You should get the dependencies and configure the project directories to build it correctly.
(liblogicalaccess/sample/basic)
## Debian/Ubuntu Build
Install build tools and dependencies
```shell
sudo apt-get install g++ make cmake libboost1.55-dev libboost-system1.55-dev libboost-filesystem1.55-dev libboost-date-time1.55-dev libboost-chrono1.55-dev libboost-thread1.55-dev libpcsclite-dev libssl-dev pkg-config
```
You can go in the folder liblogicalaccess and build it.
```shell
cd liblogicalaccess && mkdir build && cd build && cmake -DCMAKE_BUILD_TYPE=[Release/Debug] -DCMAKE_INSTALL_PREFIX=$PWD/install .. && make install
```

To create debian packages, please see [[this page|Debian-Ubuntu-Build-Packages]].
## Linux Build
Be aware about the following additional Linux dependencies:
  * [pcsc-lite](http://pcsclite.alioth.debian.org/): PC/SC layer on linux
  * libboost >= 1.54
When you have build the general and Linux dependencies, you will have to move all the includes in the folder liblogicalaccess/packages/include and the librarys on liblogicalaccess/packages/lib. after you will have to go in the folder liblogicalaccess and build.
```shell
cd liblogicalaccess && mkdir build && cd build && cmake -DCMAKE_BUILD_TYPE=[Release/Debug] -DCMAKE_INSTALL_PREFIX=$PWD/install .. && make install
```

## Windows Build

Every dependency is available on a [Maven repository provided by ISLOG](http://artifacts.islog-services.eu/archiva/repository/releases-external) or could be downloaded separately from their author.

  - Install [Microsoft Visual Studio 2013 Update 4](http://msdn.microsoft.com/en-us/vstudio/aa718325.aspx) and add MSBuild bin directory (C:\Program Files (x86)\MSBuild\12.0\Bin) to your PATH.
  - Install [Microsoft Windows SDK for Windows 8](http://msdn.microsoft.com/en-us/windows/desktop/hh852363.aspx) (''optional'', only to build the COM layer)

Be aware about the following additional reader dependencies on Windows:
  * [pcproxapi](http://www.rfideas.com/): RFIDeas readers API
  
#### CMake installation
Download **CMake Win32 installer** from the [website](http://www.cmake.org/) and install it.\\
Choose to add CMake on your PATH.

Because we use Visual Studio 2012 by default on build scripts and if you want to also target Windows XP / Windows Server 2003 operating systems with v110_xp toolset, then please install CMake >= 2.8.11.

We have made different scripts (in the folder scripts) to help the build on windows:
```shell
Generate[Win32\X64]Solutions.bat //Create the solutions for Relase mode
Generate[Win32\X64]Solutions-debug.bat //Create the solutions for Debug mode
Generate[Win32\X64]BasicSolution.bat //Create the solutions for sample code (samples/basic)
cleancmake.bat //use it to clean the CMakeCache.txt and CMakeFiles folder before switch to another Arch/Build mode.
```


#### Maven installation
Download **Maven 3.2.1** from the [Apache Software Foundation website](https://maven.apache.org/).
Set M2_HOME environment variable to your Maven root directory, and M2 to %M2_HOME%\bin directory.
Add %M2% to your PATH.

Configure %M2_HOME%\conf\settings.xml file and add the following profile under <profiles> node:
```xml
<profile>
  <id>islog</id>
  <repositories>
	  <repository>
		  <id>releases-external</id>
		  <name>ISLOG Releases External Repository</name>
		  <url>http://artifacts.islog.com/repository/releases-external</url>
		  <releases>
			  <enabled>true</enabled>
		  </releases>
		  <snapshots>
			  <enabled>false</enabled>
		  </snapshots>
	  </repository>
	  <repository>
		  <id>rfid-releases</id>
		  <name>RFID Releases Repository</name>
		  <url>http://artifacts.islog.com/repository/rfid-releases</url>
		  <releases>
			  <enabled>true</enabled>
		  </releases>
		  <snapshots>
			  <enabled>true</enabled>
		  </snapshots>
	  </repository>
  </repositories>
  <activation>
	  <activeByDefault>true</activeByDefault>
  </activation>
</profile>
```

Maven requires Java Runtime to run. If you don't have it yet, please install the JRE and be sure JAVA_HOME environment variable is defined.

Then open a command prompt and run **mvn install** to download/install dependencies, build and make a local x86/x64 release.
#### Build dependencies
On Windows, you shouldn't have to do that as we already provide dependencies on a Maven repository.
But you could want to change dependencies version quicker that what we provide in the repository.