IDoT - Identification of Things

The authentication can be done in many levels:

* Node/Device level
* Application level
* User (logged in) level

Authentication at the device level may not be sufficient because a hacker can get the device and install another app (or modify the existing one) to send transactions to the network.

So we need device + application authentication.


## Regarding AergoLite

How to sign transactions on a safe way?

How to avoid a hacker to sign it?

How to store the private key?


## Transaction signing

### Option 1 - the library does everything

This is easier for the developer


### Option 2 - the signing is done by the application

Instead of the library doing the signing it could send the serialized transaction back to the application so it could check if it is the one it generated and then it could sign it.

The library must work in a consistent way in this case (only with this option) otherwise the hacker could use another program to load the library with another parameter to make the signing.

The SQL commands that failed are not included in the final transaction.

---

the application itself could be code-signed, so the attacker cannot modify it

can the hacker use another app for the attack?

can he send commands to this app?

what about DLL/library injection?

what about drivers or kernel modules?

maybe the library can be code-signed too, and checked on load

* but: they can compile another from source-code

in some cases (C, C++) the library can be statically linked to the application, and code-signed

---

Idea: generate the PK from the data present in RAM, from the code section (because the data section can change)

Problem: another process can read the memory from this process or from the executable file and generate the PK

---

# Check

## ARM

ARM TrustZone

https://developer.arm.com/ip-products/security-ip/trustzone

Key-hiding on the ARM platform

https://www.sciencedirect.com/science/article/pii/S1742287614000139

TrustKernel T6 (open source)

https://www.trustkernel.com/en/products/tee/t6.html

Trustonic (ARM, Gemalto and Giesecke & Devrient)

https://www.trustonic.com/solutions/iot-security/

Samsung Knox

https://en.wikipedia.org/wiki/Samsung_Knox

https://www.samsungknox.com/en


## AMD

Uses the ARM TrustZone

Secure Memory Encryption (SME)


## Intel

Many security features

https://www.intel.com/content/www/us/en/security/hardware/hardware-security-essentials-solution-brief.html


## Microcontrollers

Microchip created hardware for Google and Amazon IoT usage:

https://www.microchip.com/design-centers/internet-of-things

Securing raspberry pi with microchip:

https://www.zymbit.com/securing-raspberry-pi/

Microchip SAM-L11

https://www.microchip.com/promo/sam-l10-and-l11-microcontroller-family

STM

https://www.st.com/en/microcontrollers-microprocessors/stm32l5-series.html

Espressif ESP32

https://medium.com/the-esp-journal/understanding-esp32s-security-features-14483e465724

https://docs.espressif.com/projects/esp-idf/en/latest/security/secure-boot.html


Citadel - identification of device by the uninitialized RAM

https://www.intrinsic-id.com/products/citadel/


## Mixed

Two approaches to x86 memory encryption

https://lwn.net/Articles/686808/

Linux kernel patch which provides CPU-only based encryption

https://en.wikipedia.org/wiki/TRESOR#TRESOR.27s_approach

Using a USB token or security key

https://github.com/solokeys/solo


#### TPM

> One of the extremely valuable functions of a Trusted Platform Module (TPM) chip is its ability to seal a private key under the hash of the code that will use it. This means that one can create a private key which can only be read by a a piece of code that hashes to a certain value.
>
> By using this technology, we can essentially emulate a smart card in software: we can create a private key that can never be read; it's only possible to ask the hardware to sign a message using this key.


## Partnership

We can analyze the opportunity of partnership with:

* Either ARM, Trustonic, TrustKernel or Samsung (Knox)
* Microchip
* Espressif


## Options

AergoLite could be released/compiled with a "regular" security (for existing mobile, IoT and computers) and with extended/complete security (for chips that support it)
