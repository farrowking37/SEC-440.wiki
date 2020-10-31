# Overview
As part of my research into HSM for my Network Privacy Project, I wanted to try implementing a HSM in my own network. After consulting with my professor, my first instinct was to try and utilize Amazon's CloudHSM service to perform TLS/SSL offload. However, my Amazon Educate account did not give me permission to utilize this service, so I began to look elsewhere. My professors other suggestion, SoftHSM, is what I ended up configuring. 

# What is SoftHSM?
SoftHSM is a software utility created by OpenDNSSEC. It seeks to emulate most of the security features of an HSM that are normally implemented in hardware. By creating a virtualized store using SoftHSM, the process of accessing an HSM through a standard PKCS #11 interface can be simulated and demonstrated. Keys can be created, sent into SoftHSM through the virtual interface, and stored securely within the program.

# Setup
## Step 1: Installing SoftHSM.
The first step in this process was to install SoftHSM. SoftHSM can be downloaded as a package from OpenDNSSEC's website. I installed the most recent version available at time of writing, which is SoftHSM version 2.6.1. I installed it using the command `sudo wget https://dist.opendnssec.org/source/softhsm-2.6.1.tar.gz`

With the package downloaded, I unzipped it with the command `tar -xzf softhasm-2.6.1.tar.gz`. Changing directories into the folder created, I attempted to run the automatic configuration script using `./configure`, but was notified that I did not have a C comipiler in my $PATH variable.

This was fixed by simply installing a C compiler. GCC is included by default as part of the build-essentials package for Ubuntu 18.04, so I installed it using the command `sudo apt install build-essentials`. After completing this process, I attempted to run the script again. I was stopped by a new error, this time notifying me that the configuration script could not find OpenSSL headers. To rectify this issue, I had to install the libssl-dev package using the command `sudo apt install libssl-dev`.

After these two fixes, the configuration script ran smoothly. I then had to install the program using the two commands `sudo make` and `sudo make install`, both of which I ran within the directory created by the tar command. After running the final command, the program was installed and could be accessed as `softhsm2-util`.

## Step 2: Initializing a SoftHSM token.
The next step in getting the software working was to initialize a SoftHSM token. To initialize the token, I entered the command `softhsm2-util --init-token --slot 0 --label "Token-1"` After entering this command, I was asked to create an SO Pin and a user pin. These are used to reinitalize the token and to interact with the token respectively. I used the site [passwordsgenerator.net](https://passwordsgenerator.net/) to generate 2 random 16 character strings to use for these tokens, though tokens as long as 255 characters would have been allowed.

After I performed this, I was notified that the token had been initialized, and reassigned to slot number 311603468.

## Step 3: Using SoftHSM to create encryption keys and encrypt data.
Now that I had SoftHSM installed and configured, I had to create a program to interact with the virtualized PKCS#11 interface, create a key, and use that key to encrypt some arbitrary data to show that SoftHSM was working as intended. To do this, I decided to work in Python, as it is a language that I am familiar with and I was confident that there would be a strong library for working with PKCS interfaces built within it. 

I found the package python-pkcs11 which is was available for Python version 3. To install it, I had to install pip on my linux machine. I used the following commands to install the package.
1. `sudo apt install python3-pip`
2. `sudo pip3 install python-pkcs11`

With the package installed, I could use it within my programs to interact with PKCS#11 interfaces, including the virtualized one created by SoftHSM.

I wrote a simple program that opened a session with the virtual interface, connected to the soft token I created in step 2, created an encryption key, and used it to encrypt a text message that I sent. You can find my full program stored in the "SoftHSM" folder within this github repo.


# Reflection
Overall, SoftHSM is a fairly easy to install and use piece of software. However, it does have a few interesting characteristics that I find can make it tricky to work with. Firstly, there is no obvious way to keep track of the keys that you have created on each soft token. Whether this is because I do not have full knowledge of how to interact with PKCS#11 interfaces, or it is a quirk of SoftHSM is hard for me to diagnose. In addition, it requires a few prerequisites that go unstated in it's documentation. Only by finding other installation guides was I able to successfully install the utility.


# References
https://medium.com/faun/hsm-hardware-security-module-vs-softhsm-d9e303683d9e

https://medium.com/faun/install-and-configure-softhsm-with-ubuntu-2375f32bb20a

https://www.howtoforge.com/tutorial/how-to-install-and-use-softhsm-on-ubuntu-1604-lts/