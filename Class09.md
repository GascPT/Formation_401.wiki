#  Protecting Data at Rest with Device Encryption

## What is Public Key Infrastructure (PKI)?
Public Key Infrastructure (PKI) is a system of hardware, software, and policies used to manage digital certificates and public-private key pairs. PKI provides a secure way to exchange information and ensure the authenticity, confidentiality, and integrity of that information.

PKI is used in a variety of applications, such as:

- Secure communications: PKI is used to establish secure communications between two parties, such as in secure email or secure web browsing.

- Digital signatures: PKI is used to create digital signatures that can be used to verify the authenticity of digital documents.

- Authentication: PKI is used to authenticate users, devices, or applications, ensuring that they are who they claim to be.

## Name the three main components which make up PKI.
The core components of a PKI system are:

- Certificate Authority (CA): The CA issues digital certificates that bind a public key to an entity, such as a person, organization, or device. The CA acts as a trusted third party and verifies the identity of the entity before issuing a certificate.

- Public Key: A public key is a cryptographic key that is made public and can be freely distributed. It is used to encrypt data that is intended to be decrypted only by the corresponding private key.

- Private Key: A private key is a cryptographic key that is kept secret and known only to the owner of the public-private key pair. It is used to decrypt data that was encrypted with the corresponding public key.

## How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server.
To explain the role of PKI in protecting traffic between a browser and a web server to a non-technical friend, I would use the following analogy: Imagine that you want to send a secret message to your friend, but you want to make sure that no one else can read it. You can use a special lock that has two keys: one key to lock the box and another key to open it. You keep the key to open the box a secret and give the box with the lock to your friend. Your friend can now put the message in the box, lock it with the lock you gave them, and send it back to you. When you receive the locked box, you use the key you kept to open it and read the message. PKI works in a similar way, where the public key is like the lock and the private key is like the key that unlocks the lock. When you access a website using PKI, your browser sends a request to the website, which responds with a public key. Your browser then encrypts the data using the public key before sending it to the website. Only the website with the corresponding private key can decrypt the data, ensuring that the traffic between your browser and the website is secure and cannot be read by anyone else.


## What is the main weakness of the PKI architecture?


The main weakness of the PKI architecture is the potential compromise or loss of the private key. If an attacker gains access to the private key, they can decrypt any traffic that was encrypted with the corresponding public key. Additionally, if a private key is lost, it can be difficult or impossible to recover encrypted data. PKI relies on the secure storage and management of private keys to maintain the security of the system.


## Things I want to know more about