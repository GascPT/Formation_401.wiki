# Malware Traffic Analysis with Wireshark

Malware traffic analysis with Wireshark involves using the popular network protocol analyzer, Wireshark, to capture and analyze network traffic that may be associated with malware infections or malicious activities. Wireshark allows you to inspect individual packets in the network traffic, which can provide valuable information for identifying and analyzing malware.

Here is a general overview of the process of malware traffic analysis with Wireshark:

1. Capture network traffic: Start by capturing the network traffic that you suspect may contain malware. You can do this by running Wireshark on a computer connected to the network you want to monitor. Wireshark supports various capture methods, including capturing traffic from specific network interfaces or reading capture files.

2. Filter relevant traffic: Since network traffic can be extensive, it's important to filter out irrelevant traffic to focus on the specific packets or conversations of interest. You can apply display filters in Wireshark to narrow down the captured traffic based on IP addresses, protocols, ports, or other criteria. This step helps you isolate potential malware-related traffic.

3. Inspect packet details: Once you have filtered the traffic, you can select individual packets to inspect their details. Wireshark provides a wealth of information about each packet, including source and destination IP addresses, ports, protocols, payload data, and more. Look for any anomalies or suspicious patterns in the packet contents.

4. Analyze packet payloads: Malware often communicates with its command-and-control (C2) servers or performs malicious activities by exchanging data over the network. Analyzing the payload of suspicious packets can provide insights into the malware's behavior. Pay attention to any encrypted or obfuscated data, unusual communication patterns, or specific protocols used by the malware.

5. Follow the traffic flow: While inspecting individual packets is useful, it's also essential to analyze the overall flow of traffic. Identify the communication patterns, session establishment, and termination, as well as the frequency and volume of traffic between hosts. This analysis can help you understand the relationships and dependencies between different hosts or components involved in the malware activity.

6. Leverage external resources: Wireshark integrates with external resources, such as threat intelligence feeds or malware databases, that can provide additional information about known malicious IP addresses, domains, or patterns. You can use these resources to cross-reference the captured traffic and identify any known malware indicators.

7. Document findings: Throughout the analysis, make sure to document your findings, including notable packets, suspicious activities, identified indicators of compromise (IoCs), and any relevant metadata. This documentation is crucial for reporting, further investigations, or sharing information with other security professionals.

## Questions

### You just started a new job as a Malware Analyst. Explain your job responsibilities to a family member.

As a Malware Analyst, my job responsibilities involve analyzing and understanding malicious software. I investigate different types of malware to determine how they work, their intended purpose, and the potential risks they pose to computer systems and networks. I focus on identifying and mitigating malware threats to ensure the security of systems and protect against unauthorized access or data breaches.

### What are the six steps of the Malware Analysis process? What’s a good mnemonic you can use to remember it?

The six steps of the Malware Analysis process, using the mnemonic "P.R.E.P.A.R.E.," are as follows:

P - Preserve: This step involves preserving the malware sample in its original state without executing or modifying it. It ensures that the sample can be analyzed accurately, without losing any important information.

R - Record: In this step, I record relevant information about the malware, such as the file name, source, and associated indicators of compromise (IoCs). This information aids in categorizing and identifying similar malware in the future.

E - Examine: During the examination step, I study the malware's characteristics, such as its file structure, behavior, and potential infection vectors. Various tools and techniques are used to understand how the malware operates and interacts with the compromised system.

P - Analyze: In this step, I analyze the malware's code, functions, and algorithms in detail. This helps me understand its functionality, potential payloads, and any communication with external entities like command-and-control (C2) servers. It provides insights into the malware's purpose and potential impact.

A - Produce: The produce step involves generating a comprehensive analysis report. This report summarizes the findings from the previous steps, including the malware's behavior, identified IoCs, potential mitigation strategies, and recommendations for preventing future infections.

R - Remediate: The final step focuses on remediation. It entails taking appropriate actions to remove or quarantine the malware from affected systems, patching vulnerabilities, updating security software, and implementing measures to prevent future infections.

### You are tasked with analyzing a new malware sample. Which type of malware analysis would you conduct first and why?

When tasked with analyzing a new malware sample, the first type of malware analysis I would conduct is static analysis. Static analysis involves examining the malware sample without executing it. This approach focuses on understanding the structure, code, and behavior of the malware through techniques such as examining file headers, disassembling or decompiling code, and identifying potentially malicious functions or routines.

Static analysis is a safe starting point as it does not involve running the malware, which could potentially harm the system or trigger unwanted actions. It provides valuable insights into the malware's characteristics, such as file metadata, strings, encryption, and potential indicators of malicious intent. This analysis helps identify initial IoCs, understand potential impact, and determine the appropriate next steps for further analysis or mitigation.