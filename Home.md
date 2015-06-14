## Introduction

Welcome to the **LibLogicalAccess** project web page, an open source **RFID library** developed in **C++** for **Linux / Windows**, also available on **C#**, Delphi, WinDev… for who are using the Microsoft operating system (using a **COM** wrapper).
## Supported hardware

LibLogicalAccess library provides low level commands access and high level generic abstraction for several chip and reader (**PC/SC** readers like OMNIKEY, STid readers …) of the market on 125Khz (**EM4102, HID Prox** …), 13.56Mhz ISO14443 / ISO15693 (**Mifare Classic, Mifare DESFire, HID iClass** …) and 433Mhz frequencies.

You can find the supported hardware list details on this page.
## Install LibLogicalAccess

Download the binary for your development environment
Follow this Installation instructions

## Build LibLogicalAccess

Download the source for your development environment
Follow this build instructions

## Documentation

The generated doxygen API documentation is available here.
That said, you should take a look on the following pages to better understand how to use it:

* Quick How To examples (C++)
* Abstraction layer description
* How it work ? Why so many plugins ?

* Chip examples:
 * Mifare Classic examples
 * Mifare DESFire examples
 * Mifare DESFire EV1 examples
 * Mifare DESFire EV2 examples
 * HID iClass examples
 * HID Prox examples
 * SAM (Secure Access Modules)

* Reader examples:
 * HID Omnikey readers (PC/SC) examples
 * STid STR readers examples
 * ELA SCIEL readers examples

* Frequent issues and questions (FAQ)
* Frequent issues and questions of LibLogicalAccess developers

Use this SDK in other languages on Windows:
* DotNet (C#)
* Delphi
* Old VB6

Any question about the library? Please use the mailing list.
If you have a problem or you have a smart idea to propose, you can open a Issues on our github here, we will be happy to answer it !
And in case you want to contribute to the developpement, you will have more information about it here.
## Common questions
# Is it free?

Yes, totally. But you have to respect the license terms.
What is the license of this library?

LGPL
# Is it Open Source?

Yes.

Because of a few legal issues, we had to do some architectural review to match licenses and NDA from several hardware companies. LibLogicalAccess C++ code is completely open, but some dynamic plug-ins not provided with official releases, like HID iClass chips, are closed source. No choices.
COM layer for use on high level languages like C# is not yet open source ; need to clean some internal dependencies first.
# Who we are?

The project has grown as an internal RFID library on ISLOG company for products targeting the access control industry. As it became mature, it was split into an independent public project available to the community. Today, it is still mainly maintained by ISLOG as it is an important product component.

To be less company oriented and more personal, we are three main contributors working at ISLOG: Maxime C., Arnaud H. and Adrien J..
# Why another RFID library?

Well, this question didn't exists when this library was created as it was before most current available libraries dealing with RFID. But we make a difference ; a good or a bad one, it depends what you are looking for ;)

* the library is totally developed in C++. It is not a C library that you can build on your C++ project. It is a C++ library !
* some projects require native library because they have to run close to the system, it's why C++ is a respectable choice over python, java or other languages.
* COM objects for C#, Delphi, VB… use. A C# GUI library exists internally but there is no plan to distribute it for now.
* Windows and Linux compliant, 32-bit and 64-bit. We also did few successful builds and even test project runs on Mac OS but it is not officially supported.
* not limited to NFC and ISO 14443. It is not a NFC library, NFC is a part of the library, huge different point of view.
* not dependent to a hardware company
* created in 2005, it was completely review in 2008 to add generic abstraction, it is still highly maintained in 2014
* support several worldwide used access control RFID technologies
* it doesn't have any goal to manage modulation, collision … That's the purpose of drivers or other libraries like libnfc. This library is one level above this stuff.

# Why that name?

That's an easy one. The project came from ISLOG company which at the beginning was only specialized in logical access solution. It textually means “Library for Logical Access”. But it's restrictive as logical access is only one use case of the library. Again historical reason. librfid name is already overused on the web and we found LibLogicalAccess name cool enough to keep it. Maybe it's just not good enough for marketing…
