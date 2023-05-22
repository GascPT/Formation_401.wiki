# Intrusion Detection and Prevention Systems (IDS/IPS)

Network Intrusion Detection Systems (NIDS) are important security tools that monitor network traffic for potential threats and malicious activities. Here are the pros and cons of using NIDS:

<u>Pros</u>:

1. Threat detection: NIDS can identify and alert organizations to potential network intrusions, including unauthorized access attempts, malware infections, and suspicious activities. This helps in mitigating security breaches and minimizing damage.
2. Real-time monitoring: NIDS continuously monitor network traffic in real-time, providing immediate detection and response to security incidents. This enables quick action to be taken to prevent or minimize the impact of an attack.
3. Network-wide visibility: NIDS can monitor the entire network infrastructure, including multiple devices, systems, and applications. This allows for comprehensive visibility into network activities and facilitates centralized management and monitoring.
4. Compliance and regulatory requirements: Implementing NIDS can help organizations meet compliance standards and regulatory requirements, such as the Payment Card Industry Data Security Standard (PCI DSS) or the Health Insurance Portability and Accountability Act (HIPAA).
5. Incident response and forensics: NIDS can provide valuable data for incident response and forensic analysis. By capturing and analyzing network traffic, NIDS can assist in investigating security incidents, identifying the root cause, and developing appropriate countermeasures.

<u>Cons</u>:

1. False positives: NIDS may generate false positive alerts, indicating a threat where none actually exists. These false alarms can be time-consuming to investigate and may lead to alert fatigue, where genuine threats are overlooked amidst a sea of false alerts.
2. False negatives: NIDS can also miss certain types of sophisticated or zero-day attacks, where the attack patterns are unknown or evasive. This leaves the organization vulnerable to new and emerging threats that the NIDS fails to detect.
3. Performance impact: Implementing NIDS involves capturing, analyzing, and processing network traffic, which can impose a performance overhead on the network infrastructure. In high-traffic environments, this may result in network latency or congestion.
4. Complexity: NIDS deployment and management can be complex, requiring expertise in network security and continuous monitoring. It may involve tuning the system, updating detection rules, and ensuring compatibility with other security tools.
5. Privacy concerns: NIDS inspect network traffic, which can raise privacy concerns, particularly if the system captures and analyzes sensitive or personal information. Appropriate measures should be taken to address privacy considerations and comply with applicable regulations.

## Questions

### List 2 differences between firewalls and an IDS?

- Function: Firewalls act as a barrier between networks, controlling incoming and outgoing network traffic based on predefined rules. They primarily focus on network traffic filtering and access control. On the other hand, IDS systems monitor network traffic for suspicious activities and potential security breaches, providing detection and alerting capabilities.
- Placement: Firewalls are typically deployed at network boundaries, such as between an organization's internal network and the internet, to protect the network as a whole. IDS systems, both network-based (NIDS) and host-based (HIDS), are placed strategically within the network infrastructure or on individual hosts to monitor specific areas or systems.

### Under what circumstances would you choose a network-based IDS over a host-based IDS?

- Network-based IDS (NIDS) is generally preferred when there is a need to monitor and protect the entire network infrastructure. It provides a centralized approach to detect and respond to threats across multiple systems and devices within the network.
- NIDS is particularly useful in large-scale environments where deploying individual host-based IDS (HIDS) on each system is impractical or resource-intensive. It offers broader visibility into network traffic, making it suitable for detecting and analyzing network-level attacks, unauthorized access attempts, and anomalies that may span multiple hosts.

### Name 3 major drawbacks of a NIDS?

- False positives: NIDS can generate a significant number of false positive alerts, indicating potential threats that are actually benign. These false alarms can lead to wasted time and resources investigating non-existent threats.
- Limited visibility within encrypted traffic: NIDS may face challenges in inspecting encrypted traffic, as the payload is typically encrypted and not directly visible to the system. This can hinder the detection of malicious activities and threats concealed within encrypted communications.
- Performance impact: NIDS can introduce network latency and performance overhead due to the need to capture, analyze, and process network traffic in real-time. In high-traffic environments, this can impact network performance and throughput.
