# Overview
As part of my research into HSM for my Network Privacy Project, I wanted to try implementing a HSM in my own network. After consulting with my professor, my first instinct was to try and utilize Amazon's CloudHSM service to perform TLS/SSL offload. However, my Amazon Educate account did not give me permission to utilize this service, so I began to look elsewhere. My professors other suggestion, SoftHSM, is what I ended up configuring. 

# What is SoftHSM?
SoftHSM is a software utility created by OpenDNSSEC. It seeks to emulate most of the security features of an HSM that are normally implemented in hardware. By creating a virtualized store using SoftHSM, the process of accessing an HSM through a standard PKCS #11 interface can be simulated and demonstrated. Keys can be created, sent into SoftHSM through the virtual interface, and stored securely within the program.

# Setup
## Step 1: Installing SoftHSM.
The first step in this process was to install SoftHSM. SoftHSM can be downloaded as a package from OpenDNSSEC's website. I installed the most recent version available at time of writing, which is SoftHSM version 2.6.1. I installed it using the command `sudo wget https://dist.opendnssec.org/source/softhsm-2.6.1.tar.gz`

With the package downloaded, I unzipped it with the command `tar -xzf softhasm-2.6.1.tar.gz`. Changing directories into the folder created, I attempted to run the automatic configuration script using `./configure`, but was notified that I did not have a C comipiler in my $PATH variable.

This was fixed by simply installing a C compiler. GCC is included by default as part of the build-essentials package for Ubuntu 18.04, so I installed it using the command `sudo apt install build-essentials`


# References
https://medium.com/faun/hsm-hardware-security-module-vs-softhsm-d9e303683d9e

https://medium.com/faun/install-and-configure-softhsm-with-ubuntu-2375f32bb20a

https://www.howtoforge.com/tutorial/how-to-install-and-use-softhsm-on-ubuntu-1604-lts/