# Overview
As encrypted communicated becomes the de-facto standard on the internet, many companies will face the question of how they protect their security keys. For many smaller organizations, this may be a task that is handled by their hosting vendor. However, for larger companies, or companies that wish to maintain more control over their network, what solutions exist to safeguard their private keys? On this page I intend to collect my research on modern techniques, with a focus on discussing how Hardware Security Modules operate. 

# What Are Private Keys?
A private key is one half of an asymmetric key pair, the public key being the other half [1]. Private keys are used to decrypt any messages that are encrypted with the matching public key [1]. In this way, if Alice wants to send a private message to Bob, she can simply encrypt that message with Bob's public key [1]. This guarantees that only Bob will be able to read the message, as only his private key is able to decrypt the data. Bob, likewise, could encrypt a message with Alice's public key to ensure that the contents of his message couldn't be read by anyone else. Asymmetrical encryption is the backbone of the TLS handshake, where it is used to exchange secret information that can be used to establish a more efficient symmetrically encrypted tunnel [1]. Therefore, it is critically important that websites protect their private keys from unauthorized access [2]. Should their private key fall into an attacker's hands, that attacker would be able to spy on all the communication between a service and it's end users [2]. If this communication included sensitive customer information like personally identifiable information (PII) or protected card information (PCI) it could cause significant damage to both the customer and the service owner [2].

# Methods and Best Practices Regarding Securing Private Keys
Firstly, if at all possible it is best practice to secure private keys 

# References

| | Citation |
| -- | -- |
| 1 | “How Does SSL Work?” Cloudflare, Cloudflare, 21 Nov. 2019, https://www.cloudflare.com/learning/ssl/how-does-ssl-work/ 
| 2 | Drury, Sara. “Securing Private Keys and Certificates: DigiCert Blog.” DigiCert, 5 Nov. 2015, www.digicert.com/blog/securing-enterprise-keys-and-certificates-should-be-a-priority/.  
| 3 | Cooper, Mike. “Best Practices for Securing Private Keys.” Revocent, 8 Sept. 2016, revocent.com/best-practices-for-securing-private-keys/. 



