# Data file encryption

## Applying The CIA Triad To Your Enterprise File Transfer

Preserving the CIA triad for enterprise file transfer involves implementing measures to ensure confidentiality, integrity, and availability of data. Here are some steps you can take:

1. Confidentiality: Implement access controls and encryption to prevent unauthorized access to sensitive files.
2. Integrity: Use file transfer protocols that ensure data integrity, such as checksums or hash values, and implement measures to prevent data tampering or corruption.
3. Availability: Ensure that the file transfer system is reliable and available to authorized users as needed.


## What Are MD5, SHA-1, and SHA-256 Hashes, and How Do I Check Them?

MD5, SHA-1, and SHA-256 are all types of cryptographic hash functions used to generate a unique digital fingerprint of a file or message. These hash functions are widely used in digital security to ensure the integrity of data and to detect any changes or tampering that may have occurred during transmission or storage.

MD5 is a widely used hash function that generates a 128-bit hash value. However, due to vulnerabilities in the algorithm, it is no longer considered secure for use in many applications.

SHA-1, on the other hand, is a more secure hash function that generates a 160-bit hash value. However, it too has been found to have vulnerabilities and is no longer recommended for use in new applications.

SHA-256 is currently the most secure hash function available, generating a 256-bit hash value. It is widely used in digital signatures, password storage, and other applications that require strong security.

To check the hash value of a file using any of these hash functions, you can use a hash verification tool that computes the hash value of the file and compares it to the known hash value for that file. If the hash values match, the file is considered to be intact and has not been altered or corrupted.

To check the MD5 hash value of a file on Windows, you can open a command prompt window and use the "CertUtil" command followed by the file path and the "MD5" option, like this:


`certutil -hashfile "C:\path\to\file" MD5`

To check the SHA-1 or SHA-256 hash value of a file, you can replace "MD5" with "SHA1" or "SHA256" in the command.

In addition to using hash functions to verify the integrity of files, it is also important to use secure file transfer protocols and to implement measures to prevent data tampering or corruption. By ensuring the integrity of data, you can help to protect against data breaches, cyberattacks, and other security threats that can have serious consequences for individuals and organizations.

## Questions
###  You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?

As the person responsible for the company's file server, it is important to take steps to preserve the three elements of the CIA triad, which are confidentiality, integrity, and availability.

1. Confidentiality: To ensure confidentiality, you can implement access controls to restrict access to sensitive files to authorized users only. This can be achieved through the use of user accounts with strong passwords, role-based access control, and other security measures. You can also use encryption to protect the files from unauthorized access if they are transmitted over the network or stored on a portable device.

2. Integrity: To ensure integrity, you can implement measures to prevent data tampering or corruption. This can be achieved through the use of file transfer protocols that provide data integrity checks, such as checksums or hash values. These checks ensure that the files are not tampered with during transmission or storage. You can also implement measures to prevent data corruption, such as redundant storage, backups, and disaster recovery plans.

3. Availability: To ensure availability, you can ensure that the file server is reliable and accessible to authorized users as needed. This can be achieved through regular maintenance, monitoring, and testing. You can also implement measures to prevent downtime, such as redundant hardware and network connections, and disaster recovery plans.

In addition to these measures, it is important to regularly review and update your security policies and procedures to stay up to date with the latest threats and vulnerabilities. You can also provide regular training and education to employees on best practices for data security, such as safe file transfer protocols, password hygiene, and how to identify and report suspicious activity.

By taking these steps, you can help to ensure that your company's file server is secure and that sensitive data is protected against unauthorized access, tampering, and loss.

###    Explain how hashing verifies data integrity using non-technical terms.

Hashing is a method used to verify the integrity of data. It works by creating a unique digital fingerprint of the data called a hash. This fingerprint is a fixed length string of letters and numbers that is unique to the data being hashed. Think of it like a barcode that uniquely identifies a product.

When data is hashed, any slight change to the original data, such as adding or deleting a single character, will result in a completely different hash value. This is because the hash algorithm takes into account every bit of data when computing the hash value.

To verify the integrity of data using hashing, you can compare the hash value of the original data with the hash value of the received data. If the two hash values match, it means that the received data is identical to the original data and has not been modified or corrupted during transmission. If the hash values do not match, it means that the received data has been modified in some way and should be treated as suspect.

For example, imagine you want to send a sensitive document to someone over email. To ensure that the document has not been modified during transmission, you can generate a hash value of the document before sending it. Once the document is received, the receiver can generate a hash value of the received document and compare it to the original hash value. If the two hash values match, it means that the document is intact and has not been tampered with. If the hash values do not match, it means that the document has been altered in some way and may be compromised.

Overall, hashing is a simple but effective way to ensure the integrity of data. It provides a quick and easy way to check whether data has been modified or corrupted during transmission or storage, making it an essential tool in the world of data security.


### How is hashing and encryption different?

Hashing and encryption are both techniques used in information security, but they serve different purposes and work in different ways.

Hashing is a one-way function that takes data of any size and produces a fixed-length output, called a hash or message digest. The purpose of hashing is to create a digital fingerprint of the data that can be used to verify its integrity. Hashing is commonly used in data storage, password verification, and digital signatures.

Encryption, on the other hand, is a two-way function that takes plaintext data and transforms it into ciphertext, which can only be decrypted by someone who has the key or password to unlock it. The purpose of encryption is to protect data from unauthorized access or theft. Encryption is commonly used in data transmission, online transactions, and securing confidential information.

Another key difference between hashing and encryption is that hashing is a one-way process, meaning it cannot be reversed or decrypted. Once data is hashed, there is no way to recover the original data from the hash value. Encryption, on the other hand, is a reversible process. The ciphertext can be decrypted back into plaintext with the correct key or password.

Hashing and encryption serve different purposes in information security. Hashing is used for data integrity and verification, while encryption is used for data confidentiality and protection. While both techniques are important for securing information, they are not interchangeable and should be used appropriately based on the specific security needs of a given situation.

## Things I want to know more about

- In more detail the implementation process of this Hash Algorithms.