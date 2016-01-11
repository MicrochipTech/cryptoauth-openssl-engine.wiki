##Preparation
Download and build the OpenSSL Engine for ATECC508A [here](https://github.com/AtmelCSO/cryptoauth-openssl-engine/wiki/Compile-OpenSSL-Engine-for-ATECC508A-on-Linux)

##Select Communication Protocol
- I2C for platform
- GPIO Single Wire
- UART Single Wire
- USB (AT88CK101 kit)

##Setup Hardware Abstraction Layer (HAL)
The driver, CryptoAuthLib, for ATECC508A has HAL support for many microprocessors and operating systems.  
CryptoAuthLib can be found here: http://www.atmel.com/tools/cryptoauthlib.aspx

###Implementing HAL
udev setting for CDC linux HAL

##Test the Communication

##Provision the ATECC508A

##Modify platform.h & platform.c
The provisioning process for

##Run Tests and Examples
Run the OpenSSL tests and examples found [here](https://github.com/AtmelCSO/cryptoauth-openssl-engine/wiki/Compile-OpenSSL-Engine-for-ATECC508A-on-Linux)

