# Persistence

## PowerShell Empire

PowerShell Empire is a post-exploitation framework that was developed by Adrien "gentilkiwi" Petit and initially released in 2015. It was designed to provide a command and control (C2) infrastructure for penetration testers and security professionals to simulate advanced adversary techniques in order to identify vulnerabilities and improve defenses.

The primary purpose of PowerShell Empire was to facilitate the exploitation and control of compromised systems through the use of PowerShell, which is a scripting language and command-line shell primarily used on Windows systems. It aimed to leverage the extensive capabilities of PowerShell for offensive security purposes, providing a flexible platform for post-exploitation activities.

One of the tactical advantages offered by PowerShell Empire was its ability to bypass traditional security measures. Since PowerShell is a legitimate scripting language built into Windows, it can execute commands without triggering traditional antivirus or intrusion detection systems. This allowed attackers, including nation-state actors, to carry out their activities stealthily and maintain persistence on compromised systems.

PowerShell Empire provided various modules and capabilities to perform tasks such as reconnaissance, lateral movement, privilege escalation, and data exfiltration within a compromised network. It also supported the creation of malicious PowerShell scripts and stagers, which facilitated the delivery and execution of payloads on target machines.

It's worth noting that while PowerShell Empire was actively maintained by its original creator for some time, the project is no longer actively maintained as of my knowledge cutoff in September 2021. However, it's possible that it has been forked and continued by other individuals or organizations, such as BC Security, as you mentioned. I cannot provide information on any developments or updates that may have occurred after my knowledge cutoff.

## Questions

### What is one of the major advantages of PowerShell Empire?

One of the major advantages of PowerShell Empire is its ability to leverage PowerShell, a trusted and built-in scripting language on Windows systems. This provides several benefits, including:

- Legitimacy: Since PowerShell is a legitimate tool, its usage is less likely to raise suspicion or trigger security alerts compared to using custom or third-party malware. PowerShell Empire allows attackers to blend in with normal system activity, making it harder to detect their malicious actions.

- Extensive Functionality: PowerShell provides a wide range of built-in functionalities and access to the Windows Management Instrumentation (WMI) interface, allowing attackers to perform various actions on compromised systems. This includes reconnaissance, lateral movement, privilege escalation, data exfiltration, and more.

- Flexibility and Scripting Capabilities: PowerShell is a powerful scripting language that enables attackers to create sophisticated attack scripts and modules, tailoring their activities to specific targets or objectives. This flexibility makes it adaptable for different attack scenarios.

### What are some of the APT groups that have been known to use PS Empire and into which step of the Cyber Kill Chain does the use of PS Empire fall?

While attribution in the cyber realm can be challenging, and it's difficult to definitively link specific tools to specific groups, some APT groups that have been associated with using PowerShell Empire or similar frameworks include:

- APT29 (also known as Cozy Bear or The Dukes): This Russian-linked group has been reported to use PowerShell Empire in their operations.

- APT32 (also known as OceanLotus or APT-C-00): This Vietnamese-linked group has utilized PowerShell Empire in their campaigns.

- APT33 (also known as Elfin or Magnallium): This Iranian-linked group has been reported to use PowerShell Empire for post-exploitation activities.

The use of PowerShell Empire typically falls within the "Command and Control" phase of the Cyber Kill Chain. This phase involves establishing a communication channel between the compromised systems and the attacker's infrastructure, allowing them to control and manage the compromised environment.

### What are the four main components needed to pull off an attack using PS Empire?

The PowerShell Empire framework consists of four main components:

- Listener: The listener component is set up on the attacker's machine and acts as a command-and-control (C2) server. It listens for incoming connections and communications from compromised systems. Once a connection is established, the listener facilitates the communication between the attacker and the compromised system, allowing the attacker to execute commands and control the compromised system remotely.

- Stager: The stager is responsible for initiating the initial connection between the compromised system and the attacker's listener. It is often delivered using various techniques, such as malicious documents, exploit kits, or social engineering. The stager is designed to be lightweight and stealthy, making it easier to bypass security defenses and establish the initial foothold on the target system.

- Agent: Once the initial connection is established, an agent is deployed on the compromised system. The agent serves as the implant that provides persistent access to the compromised system. It allows the attacker to execute commands, gather information, perform reconnaissance, and carry out various post-exploitation activities on the compromised system. The agent runs in memory, making it more difficult to detect and eradicate.

- Modules: PowerShell Empire provides a wide range of modules that can be loaded and executed on the compromised systems. These modules offer various functionalities to the attacker, enabling actions such as lateral movement within the network, privilege escalation, data exfiltration, persistence mechanisms, and more. These modules are designed to exploit vulnerabilities and weaknesses in the compromised system to further the attacker's goals.