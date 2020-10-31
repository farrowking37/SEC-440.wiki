# Overview
As encrypted communicated becomes the de-facto standard on the internet, many companies will face the question of how they protect their security keys. For many smaller organizations, this may be a task that is handled by their hosting vendor. However, for larger companies, or companies that wish to maintain more control over their network, what solutions exist to safeguard their private keys? On this page I intend to collect my research on modern techniques, with a focus on discussing how Hardware Security Modules operate. 

# What Are Private Keys?
A private key is one half of an asymmetric key pair, the public key being the other half [1]. Private keys are used to decrypt any messages that are encrypted with the matching public key [1]. In this way, if Alice wants to send a private message to Bob, she can simply encrypt that message with Bob's public key [1]. This guarantees that only Bob will be able to read the message, as only his private key is able to decrypt the data. Bob, likewise, could encrypt a message with Alice's public key to ensure that the contents of his message couldn't be read by anyone else. Asymmetrical encryption is the backbone of the TLS handshake, where it is used to exchange secret information that can be used to establish a more efficient symmetrically encrypted tunnel [1]. Therefore, it is critically important that websites protect their private keys from unauthorized access [2]. Should their private key fall into an attacker's hands, that attacker would be able to spy on all the communication between a service and it's end users [2]. If this communication included sensitive customer information like personally identifiable information (PII) or protected card information (PCI) it could cause significant damage to both the customer and the service owner [2].

# Methods and Best Practices Regarding Securing Private Keys
Firstly, if at all possible it is best practice to secure private keys using a HSM [2][3]. These hardware devices are designed to store important cryptographic keys, and will be discussed in greater detail in a following section [2][3]. For some companies or applications it may become impractical to use a HSM for some or all of the cryptographic keys being used in a company [3]. In these cases, there are still several best practices to follow when storing keys on a device's local filesystem.

### 1. Avoid transferring private keys across a network.
If it is impossible or impractical to use a HSM for storage of secure keys, it is best that keys be generated on the same device that they will later be used on [3]. By generating the key on another computer, and then transferring it later, you are just creating more points in which a vulnerability could potentially leak your private key [3]. These vulnerabilities could include a compromise on the device the keys were generated on, or a man-in-the-middle attack being used to grab the key as it transfers the internal network using an insecure file transfer protocol. By only generating keys on the devices we intend to use them on the overall attack surface against the keys is reduced [3].

### 2. Limit User Access
Once generated, encryption keys should only be accessible by a small set of trusted users [3]. This helps to safeguard the keys against rogue employees, as well as protecting them against and attacker who compromises an unprivileged user account [3]. By limiting the number of users that can access keys, and ensuring there are clear guidelines in place for which users get access and how that access is revoked when needed you are again reducing the number of ways the keys can be attacked [3]. Further training for employees who do have access is also a vital step in this process, as a compromise of any of these users accounts is now more damaging than a breach of a less privileged one [4].

### 3. Ongoing Monitoring
Monitoring the effectiveness of any security control is simultaneously one of the most overlooked and most critical steps in any process. While a control may seem to be working when it is first implemented, the only way to be confident in it's ability to safeguard you against an attack is to continually monitor it's performance [3]. Steps like periodically reassessing the list of users who have access to private keys and performing analysis of access logs on devices that store private keys can catch potential vulnerabilities or ongoing attacks before they have a chance to cause serious harm [3].


# What is a HSM?
HSM stands for hardware security module [5]. In essence, a HSM a device on the network that is trusted to perform the various cryptographic operations [5]. This includes the creation, management, and exchange of cryptographic keys, and can include performing the actual encryption process as well [5]. While any computer could perform these tasks, it is far preferred that a dedicated HSM be used for this task for a number of reasons [5]. These include: 

1. The use of specialized hardware to increase the security and efficiency of typical cryptographic workflow [5]
2. The use of an operating system tailored for security [5]
3. Strict network access control [5]

These features can often be built into the hardware of the HSM, making them particularly resilient against common attacks [5]. Combined with other modern techniques like centralized user access controls and key management, it is easy to securely store and manage all the keys that are required for modern networks to function [5].

# References

| | Citation |
| -- | -- |
| 1 | “How Does SSL Work?” Cloudflare, Cloudflare, 21 Nov. 2019, https://www.cloudflare.com/learning/ssl/how-does-ssl-work/ 
| 2 | Drury, Sara. “Securing Private Keys and Certificates: DigiCert Blog.” DigiCert, 5 Nov. 2015, www.digicert.com/blog/securing-enterprise-keys-and-certificates-should-be-a-priority/.  
| 3 | Cooper, Mike. “Best Practices for Securing Private Keys.” Revocent, 8 Sept. 2016, revocent.com/best-practices-for-securing-private-keys/. 
| 4 | Thakkar, Jay. “12 Enterprise Encryption Key Management Best Practices.” Hashed Out by The SSL Store™, 4 June 2020, www.thesslstore.com/blog/12-enterprise-encryption-key-management-best-practices/. 
| 5 | Smirnoff, Peter. “Understanding Hardware Security Modules (HSMs).” Cryptomathic, 13 Sept. 2017, www.cryptomathic.com/news-events/blog/understanding-hardware-security-modules-hsms. 



