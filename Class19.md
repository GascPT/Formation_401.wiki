# Cloud Detective Controls

## What is Amazon GuardDuty?

Amazon GuardDuty is a threat detection service provided by Amazon Web Services (AWS). It is designed to continuously monitor and analyze activity within your AWS environment to detect potential security threats and vulnerabilities. GuardDuty helps you protect your AWS resources, data, and applications from various types of malicious activity, including unauthorized access, compromised instances, and insider threats.

Key Features of Amazon GuardDuty:

- Intelligent Threat Detection: GuardDuty uses machine learning algorithms and integrated threat intelligence to analyze vast amounts of data and identify potential security threats. It monitors events and activities across multiple data sources, including VPC Flow Logs, CloudTrail logs, and DNS logs, to detect common attack patterns, malicious behavior, and unauthorized access attempts.

- Real-Time Alerts: When GuardDuty detects a potential threat or suspicious activity, it generates real-time alerts. These alerts provide detailed information about the detected threat, including the affected AWS resource, the type of activity, and severity level. The alerts can be sent to AWS CloudWatch Events, Amazon SNS, or integrated with other security tools for immediate action.

- Centralized Visibility: GuardDuty provides a centralized dashboard where you can view and analyze the security findings and alerts. The dashboard gives you a comprehensive overview of the security posture of your AWS environment, allowing you to prioritize and investigate potential threats.

- Easy Integration: GuardDuty seamlessly integrates with other AWS services, such as AWS CloudTrail and Amazon Macie, to provide a layered approach to security. It also supports integration with third-party security tools and services, enabling you to enhance your overall security posture and leverage existing security investments.

- Automated Remediation: GuardDuty integrates with AWS Lambda functions, enabling you to automate the response to detected threats. You can configure automated remediation actions, such as isolating affected instances, disabling compromised accounts, or blocking malicious IP addresses, to minimize the impact of security incidents.

- Cost-Effective: GuardDuty is a fully managed service, which means AWS takes care of the infrastructure and maintenance. You pay only for the usage of the service, and there are no upfront costs or long-term commitments.

GuardDuty helps AWS customers detect potential security threats and vulnerabilities in their cloud environments. By continuously monitoring and analyzing activity, it provides insights and alerts that enable timely response and proactive security measures, helping organizations strengthen their overall security posture and protect their critical assets in the AWS cloud.

## Questions

### What are some of the IoCs that GuardDuty can detect?

GuardDuty can detect various Indicators of Compromise (IoCs) that may indicate potential security threats. Some examples include:

- Reconnaissance activity: GuardDuty can detect scanning and probing activities from external sources that are attempting to gather information about your AWS resources.
- Unauthorized access attempts: GuardDuty can identify failed login attempts, brute-force attacks, or unusual authentication behavior that may indicate someone trying to gain unauthorized access to your AWS accounts or resources.
- Instance compromise: GuardDuty can detect indicators of compromised instances, such as communication with known malicious IP addresses, unexpected network traffic patterns, or suspicious process executions.
- Account hijacking: GuardDuty can detect activities associated with compromised user accounts, such as changes in user permissions, unusual API usage, or suspicious actions performed by compromised accounts.
- Malware and trojan activity: GuardDuty uses threat intelligence feeds to identify known malware or trojans by matching file hashes against a database of known malicious files.

### What are some of the data sources which GuardDuty can use?

GuardDuty leverages data from various sources within your AWS environment to detect potential security threats. Some of the key data sources include:

- VPC Flow Logs: GuardDuty analyzes network traffic data captured by VPC Flow Logs, which provide information about the source and destination IP addresses, ports, protocols, and traffic patterns within your Virtual Private Cloud (VPC).
- CloudTrail Logs: GuardDuty examines AWS CloudTrail logs, which record API calls and events across your AWS accounts, including actions taken by users, roles, and AWS services.
- DNS Logs: GuardDuty analyzes DNS query logs to identify suspicious domain name resolutions, uncommon DNS lookups, or known malicious domains.
- AWS CloudFormation: GuardDuty uses CloudFormation logs to detect unauthorized changes to your AWS resources, identify potential security misconfigurations, or track infrastructure modifications.

These data sources provide valuable insights into the activities and behavior of your AWS environment, enabling GuardDuty to detect and alert you about potential security threats.

### How does GuardDuty use access behavior to spot potential malicious activity?

GuardDuty uses access behavior analysis to identify potential malicious activity within your AWS environment. It looks for deviations and anomalies from normal access patterns to spot suspicious behavior. Here's how GuardDuty utilizes access behavior:

- Abnormal IAM Access: GuardDuty examines AWS Identity and Access Management (IAM) logs to detect unusual IAM role or user access patterns, such as excessive or unauthorized IAM role assumptions, suspicious role activity, or privilege escalation attempts.
- Geographical Anomalies: GuardDuty compares the geographical location of access attempts against historical access patterns to identify access from unexpected or suspicious locations that deviate from the normal behavior.
- Account Compromise: GuardDuty detects unauthorized access attempts, such as credential brute-forcing, compromised user accounts, or unusual user login behavior that may indicate an account takeover.
- API Call Anomalies: GuardDuty looks for unusual API call patterns, such as unusual service combinations, excessive API calls, or API calls from unexpected or suspicious IP addresses.

By analyzing access behavior and comparing it to established baselines and expected patterns, GuardDuty can identify potential malicious activity and generate alerts, allowing you to investigate and respond to potential threats promptly.