#  Protecting Data at Rest with Device Encryption

## Data Protection: Data In transit vs. Data At Rest

Data protection is a critical aspect of information security, and it involves safeguarding data against unauthorized access, disclosure, modification, or destruction. Two common categories of data protection are data in transit and data at rest.

Data in transit refers to data that is moving between systems or networks, such as emails, instant messages, and file transfers. This type of data is vulnerable to interception, tampering, or theft during transmission, and it requires specific security measures to protect it. To secure data in transit, encryption techniques such as SSL/TLS or VPN can be used. These technologies encrypt the data as it travels over networks, making it unreadable to unauthorized parties who may intercept the data.

Data at rest, on the other hand, refers to data that is stored on a computer system or storage device, such as databases, files, and backups. This type of data is vulnerable to theft, loss, or destruction when it is not being actively used, and it requires specific security measures to protect it. To secure data at rest, access controls and encryption techniques such as AES or SHA-256 can be used. Access controls limit the people who can access the data, while encryption scrambles the data in a way that makes it unreadable without the appropriate decryption key.

It is important to note that both data in transit and data at rest require different security measures to protect them. Data in transit requires security measures that protect it while it is being transmitted, while data at rest requires security measures that protect it while it is stored on a device. Additionally, it is essential to ensure that data is protected throughout its entire lifecycle, from creation to disposal.

Overall, protecting data in transit and at rest is critical for maintaining data confidentiality, integrity, and availability. Organizations should implement appropriate security measures for both types of data to reduce the risk of data breaches, theft, or loss.


## From your day to day computer use, provide examples of when data is at rest and when it is in transit.
Here are some examples of when data is at rest and when it is in transit from day-to-day computer use:

Data at rest:

- When you save a Word document on your computer's hard drive or external storage device
- When you store a photo album in a cloud storage service like Dropbox or Google Drive
- When you keep a list of passwords in a password manager like LastPass or 1Password
- When you store your financial records in a software like Quicken or QuickBooks
- When you keep a diary in a text file on your computer

Data in transit:

- When you send an email to a colleague or friend
- When you browse a website and request information from a server
- When you download a file from the internet or a file-sharing service
- When you make an online purchase and enter your credit card information
- When you stream a movie or music from a service like Netflix or Spotify

In these examples, data at rest refers to information that is stored on a computer or in the cloud, while data in transit refers to information that is moving between systems or networks. It's important to protect both types of data to maintain data confidentiality, integrity, and availability.

## Explain the role data encryption with regards to the CIA triad.

Data encryption is an essential tool for maintaining the confidentiality element of the CIA triad. Encryption involves converting plain, readable text or data into an unreadable format, making it unreadable by unauthorized parties. By encrypting sensitive data, only authorized parties who have the decryption key can access the data.

Encryption plays a crucial role in protecting data at rest, such as data stored on a hard drive, as well as data in transit, such as data sent over the internet. When data is encrypted, even if it falls into the wrong hands, it remains unreadable, ensuring that the confidentiality of the data is maintained.

However, encryption alone is not enough to ensure the overall security of data. It is essential to ensure that encryption is implemented in a way that is appropriate for the level of risk involved. This includes factors such as the strength of encryption algorithms used, the key length, and the security of key management.

Moreover, encryption alone does not protect data integrity or availability. To ensure the integrity of data, additional security measures, such as hashing or digital signatures, may be required. To ensure data availability, appropriate backups and disaster recovery plans should be in place.

Encryption is an essential tool for maintaining the confidentiality element of the CIA triad, and it should be implemented alongside other security measures to ensure the overall security of data.