#### How to increment the library version ?
  * Edit ''/pom.xml'' file and change ''project.version'' node to the new version
  * Edit ''/documentations/pom.xml'' file and change ''project.version'' node to the new version

#### Why using TomCrypt and OpenSSL? Does not OpenSSL could replace all TomCrypt implementation?
Sure it does, but using OpenSSL add several legal constraint to your project. Import/Export regulation of several governments match complexly with OpenSSL features. Using TomCrypt DES implementation for chips only requiring DES encryption could allow you to distribute your product without OpenSSL in a few efforts (if you only use HID iClass chips for example).