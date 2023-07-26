# Mimikatz:

Mimikatz is a powerful post-exploitation tool used by hackers to extract and manipulate credentials in Windows environments. Developed by Benjamin Delpy, Mimikatz is designed to demonstrate the inherent vulnerabilities in Windows authentication systems and highlight the importance of securing credentials.


## Questions

### Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.
Mimikatz is capable of performing various credential-gathering techniques, allowing attackers to extract sensitive information such as passwords and tokens. Some of the techniques include:

- Pass-the-Hash (PtH): This technique involves extracting password hashes from memory (e.g., from LSASS process) and using them to authenticate without actually knowing the plaintext password. Attackers can "pass-the-hash" to authenticate as a legitimate user.

- Pass-the-Ticket (PtT): Similar to PtH, this technique involves extracting Kerberos Ticket Granting Ticket (TGT) information from memory and using it to impersonate a legitimate user or service.

- Overpass-the-Hash (Pass-the-Key): This technique exploits the Windows DPAPI (Data Protection API) to extract plaintext passwords and keys used to encrypt data in the operating system.

- Pass-the-Cache (PtC): This technique involves extracting cached credentials from LSASS memory and using them for lateral movement or privilege escalation within the network.

- Pass-the-Certificate (PtCrt): Mimikatz can extract certificates and private keys from Windows certificate stores, allowing attackers to perform code signing or SSL interception attacks.

- Pass-the-Token (PtTgt, PtUgT, etc.): This technique allows attackers to manipulate the access tokens of processes, enabling privilege escalation or lateral movement.

### Four Ways to Defend Against Mimikatz Attacks:
    
- Credential Hardening: Use strong and unique passwords for all user accounts. Additionally, consider implementing multi-factor authentication (MFA) to add an extra layer of protection, making it harder for attackers to exploit stolen credentials even if they manage to obtain password hashes.

- Least Privilege Principle: Apply the principle of least privilege to limit user privileges to only what is necessary for their job functions. This reduces the impact of an attacker who successfully extracts credentials but has limited access due to restricted privileges.

- Mitigation Explanation - Credential Hardening: Mimikatz primarily works by extracting plaintext passwords or password hashes from memory or stored locations. By enforcing strong password policies and using unique passwords for each account, attackers face increased difficulty in using the stolen credentials. Additionally, implementing multi-factor authentication (MFA) provides an extra layer of defense since attackers would need more than just the username and password to gain unauthorized access.

- Mitigation Explanation - Least Privilege Principle: If an attacker manages to extract credentials using Mimikatz, having implemented the least privilege principle limits the damage they can do. Even with valid credentials, their access is restricted to only certain resources, reducing the chances of lateral movement and privilege escalation. This minimizes the potential impact of a successful credential-gathering attack like Pass-the-Hash or Pass-the-Ticket.






