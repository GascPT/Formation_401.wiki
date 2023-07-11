# Automated AppSec with ZAP

Zed Attack Proxy (ZAP) is a popular open-source web application security testing tool that helps identify vulnerabilities in web applications. It provides a range of features to assist in manual and automated security testing.

## Questions

### What are the three common stages of the Penetration Testing process and what tasks are performed at each one?

Reconnaissance: In this initial stage, the penetration tester gathers information about the target system or network. This includes identifying the target, understanding its infrastructure, and gathering details such as IP addresses, domain names, and open ports. The tester may use publicly available information, network scanning tools, and other techniques to gather intelligence.

Exploitation: In the exploitation stage, the tester attempts to actively exploit vulnerabilities discovered during the reconnaissance phase. This involves trying to gain unauthorized access, escalate privileges, or exploit specific weaknesses in the target system or network. Various tools and techniques are used to launch specific attacks and validate the vulnerabilities.

Post-Exploitation: Once vulnerabilities are successfully exploited, the penetration tester aims to maintain access to the target system or network. This stage involves conducting further exploration, escalating privileges, and gathering additional information. The tester may also attempt to cover their tracks to avoid detection, document the findings, and provide recommendations for remediation.

### Explain a “main-in-the-middle proxy” in non-technical terms.

Imagine you are trying to have a private conversation with someone over the phone. A "man-in-the-middle proxy" is like having an unexpected person secretly listening in and intercepting your conversation.

In the context of computer networks, a man-in-the-middle proxy refers to a malicious entity positioned between your device (e.g., computer or smartphone) and the server you are trying to communicate with. This proxy intercepts all communication passing through it, allowing the attacker to view, modify, or even block the data being exchanged.

The attacker can eavesdrop on your conversations, capturing sensitive information like passwords or personal data. They can also modify the communication in real-time, altering the content or redirecting you to malicious websites. Essentially, the attacker inserts themselves as an invisible middleman, gaining unauthorized access to your communication without your knowledge.

### What are the 2 spiders available for use in ZAP?What situations are they best suited for?

ZAP offers two spiders for web application scanning:

Traditional Spider: The Traditional Spider is a basic web crawler that systematically navigates through the web application, following links and discovering accessible pages. It is best suited for small to medium-sized applications with simple structures. The Traditional Spider is useful for mapping out the application's overall structure and identifying common vulnerabilities.

Ajax Spider: The Ajax Spider is designed to handle more complex web applications that heavily rely on JavaScript and asynchronous requests (Ajax). It can dynamically explore and interact with JavaScript-heavy components, identifying additional functionality and potential vulnerabilities. The Ajax Spider is ideal for modern web applications with advanced user interfaces and complex client-server interactions.
