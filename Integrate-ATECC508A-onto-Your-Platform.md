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
There are instructions in the CryptoAuthLib documentation to setup the HAL, see previous section.
If you are using the USB CDC kit to integrate to the ATECC508A, then you will need to add a udev discovery rule.
This discovery assumes a udev rule is active which renames the ATCK101 CDC device as a ttyATCA%n
The udev rule is:
    SUBSYSTEMS=="usb", ATTRS{idVendor}=="03eb", ATTRS{idProduct}=="2122", MODE:="0777", SYMLINK+="ttyATCA%n"

##Test the Communication
Once the communication has been setup, you will test it using the platform integration tests.

[ATECC508A Integration Tests](https://github.com/AtmelCSO/cryptoauth-openssl-engine/wiki/ATECC508A-Integration-Tests)

##Provision the ATECC508A
The provisioning process found [here](http://www.atmel.com/tools/at88ckeccroot-signer.aspx) will produce source files that contain certificate templates.  These templates will be compiled into your project as described in the next section. 

##Modify platform.h & platform.c
The provisioning process for

##Run Tests and Examples
Run the OpenSSL tests and examples found [here](https://github.com/AtmelCSO/cryptoauth-openssl-engine/wiki/Compile-OpenSSL-Engine-for-ATECC508A-on-Linux)

