## What is MIFARE SAM (Secure Access Modules)?
SAM is a Hardware Security Module, it offer a secure storage and communication with MIFARE Cards.

## What it does ?
The SAM stores the read/write Mifare key into his highly secure memory and will make the entire authentication with the Cards.   
   
Like that the Mifare key will be hidden from people with bad intentions.   
Warning: It means that if you forget the Mifare Key, the SAM is not able to give you back the Mifare Key.   
   
The SAM is also able to put a usage counter into a specified Key. After the usage counter totally used, the key is disable automatically.   
   
It has an 'X' features that are able to totally manage authentication directly with the DESFire (it needs reader compatible with 'X' features).
### Logicalacces and SAM:
**Card compatible:**   
AV1 (SAM Version 1): MIFARE Ultralight, MIFARE 1k and 4k, MIFARE DESFire, MIFARE DESFire EV1.   
AV2 (SAM Version 2): MIFARE DESFire, MIFARE DESFire EV1, MIFARE Ultralight C, MIFARE Plus.   

**SAM Supported now:**   
NXP MIFARE SAM AV1 or SAM AV2:   
P5DF081X0/T1AD2060    
P5DF081X0/T1AD2060S   
P5DF081HN/T1AD2060   
P5DF081UA/T1AD2060   
P5DF081X0/T1AR1070   
P5DF081X0/T1AR1070S   
P5DF081HN/T1AR1070   
P5DF081UA/T1AR1070   

**Current Chip who support SAM now:**   
DESFire (DES)   
DESFireEV1 (DES, AES, 3K3DES)   

**Current Reader who support SAM now:**   
PCSC/ISO7816

**TODO:**   
* Modify dumpSession AV1 to send encrypted sessionkey not plain as now.   
* Implement SAM in more MIFARE Reader.   
* Test and Fix 3K3DES (chankeyEntry don't send the good structure, ...)