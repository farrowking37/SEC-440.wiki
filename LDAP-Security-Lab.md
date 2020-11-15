# Overview
The goal of the LDAP Security Lab is to add encryption to the LDAP protocol. By default, this protocol is unencrypted, and will send authentication information in the clear as part of a request. This is obviously bad, especially when using LDAP to read the contents of a Windows Active Directory. Any user sniffing packets on the network could see a valid set of credentials be sent, and use them to log into the network.

# Prerequisites
1. A Windows Server acting as an AD DC
2. A Linux device with OpenSSL installed.

# Implementation
## Step 1: Establishing trust between Windows Server and Linux CA
In order to secure the LDAP protocol, we will be implementing the secure LDAP (SLDAP) protocol. This protocol uses TLS for encryption, requiring us to create a certificate for our Windows Server device. 

To do this, on our linux device we run the two commands `openssl genrsa -aes256 -out ca.key 4096` and `openssl req -new -x509 -days 3650 -key ca.key -out ca.crt` to create a root certificate for the Linux device. This root certificate is sent over to the Windows server. By entering in `Manage computer certificates` into the windows search bar we can open up the Windows Certificate Manager. In the left hand pane, we click on `Trusted Root Certification Authorites`, select `Actions..` and chose `Import`. We then import our root certificate to this location so that our Linux machine will be a trusted Certificate Authority for our windows device.

## Step 2: Creating Client Certificate
We now need to create a client certificate to be used for SLADP. This certificate is stored in windows, and sent by the client whenever they would like to connect via LDAP. 

To do this, we first must create a request on our windows server. This is done by creating a file named request.inf, and copying the content found [here](https://github.com/farrowking37/SEC-440/blob/main/request.inf). Note: The "ACTIVE_DIRECTORY_FQDN" needs to be changed to the FQDN of your domain.

With this request file created, we can open powershell as an administrator, change directories to be in the same directory as the request.inf file, and enter the command `certreq -new request.inf client.csr`

This will create a certificate request named client.csr that can be sent over to the Linux CA. On that device, we create a file to track the v3 extensions we will be adding to the final certificate. An example of this file can be found [here](https://github.com/farrowking37/SEC-440/blob/main/v3ext.txt). 

Then, we create the client certificate using the following command `openssl x509 -req -days 3650 -in client.csr -CA ca.crt -CAkey ca.key -extfile v3ext.txt -set_serial 01 -out client.crt`

The client.crt file must be sent back to the Windows machine, and imported into the `Personal\Certificates` folder in the same way that you inported the CA's certificate previously.

With this completed, the AD machine should be restarted to ensure that the AD SSL certificate is reloaded.

## Step 3: Connect to AD using SLDAP using Apache Directory Studio

Apache Directory Studio is an directory tooling platform that is used to interact with LDAP. I will be walking through the steps to install it on linux, though there are builds for Windows and macOS as well.

To install on linux, the tarball can be downloaded by clicking the download link [here](https://directory.apache.org/studio/download/download-linux.html). After downloading the tarball, it can be unpacked using the command `tar -xzvf ApacheDirectoryStudio-2.0.0.v20200411-M15-linux.gtk.x86_64.tar.gz `

Once the program is unpacked, it can be run by changing directories into the newly created directory, and using the command `./ApacheDirectoryStudio`.

To make an SLDAP connection, click `LDAP > New Connection` in the top navigation bar. Set a name for the connection, and enter in the IP address for the server you are connecting to in the `Hostname:` field. Set the port to 636, and the encryption method to `Use SSL encryption (ldaps://)`. If this is your first time connecting, click the small `Certificate Validation` link to be taken to the Certificate Validation preference page. Here, click the `Add` button to add the client certificate you created in step 2. 

After adding the cert click next and enter in the username and password you intend to use for the account (ex. ldapuser@domain.local, hunter2).

Click the `Check Authentication` button. If it is successful, you can click `Finish` and the connection will be initiated automatically.

# Reflection

Overall, I struggled more than I expected with this assignment. This was one of my first experiments working with LDAP, adding new trusted certificate authorities to Windows, and self signing a certificate meant for Windows. I also had issues with the LDAP client software initially, until I tried Apache Directory Studio. Many help articles recommend that you import the client.crt file on windows using the `certreq` command, but I found that this always failed when I attempted it. Other tutorials reccomend installing the Certificate Authority role on the AD server in order to take care of this process automatically. While this does appear to work, it is a major security weakness, and is not recommended. Once I had the correct software, and had managed to import the client.crt file manually on windows, the process was fairly smooth. Now that I have gotten through the hangups, I am confident that future installations would be easier.

