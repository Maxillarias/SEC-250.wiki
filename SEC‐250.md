Mod 1 - Introductions & Chapter 01

Cybersecurity: The method of defending computer systems, networks, and data from illegal access, harm, or utilization.

Return on Investment = (reduction in risk '$' - cost of control) / cost of control
Two Major Approaches:
1. Limit access to only those that need it.
2. Transform data so it is only readable to those who need it.
Defense-In-Depth: A multi-layered defense that will allow us to still mount a successful defense should one or more of our defensive measures fail.

CIA Triad: 
* Confidentiality - Protecting information from unauthorized access and disclosure. Roughly equivalent to privacy. Measures undertaken to ensure confidentiality are design to prevent sensitive information from reaching the wrong people, while making sure that the right people can in fact get it.
* Integrity - Ensuring information remains accurate and has not been modified by unauthorized parties. Integrity involves maintaining the consistency, accuracy, and trustworthiness of data over its entire life cycle. Data must not be changed in transit.
* Availability - Ensuring information and systems are accessible when needed by authorized users. Availability for any information system to serve its purpose, the information must be available when it is needed. This means that the computing systems used to store and process the information, the security controls used to protect it, and the communication channels used to access it must be functioning correctly.

Mod 2 - Key Concepts and Principles

Information security refers to the processes and methodologies that are designed to protect sensitive information or data from unauthorized access, use and misuse, disclosure, modification, destruction, or disruption.

Terms:
* Authentication: the process that companies use to confirm that only the right people, services, and apps with the right permissions can get
organizational resources.
* Authorization: The right or a permission that is granted to a system entity to access a system resource.
* IDS: An intrusion detection system (IDS) is a network security tool that monitors network traffic and devices for known malicious activity,
suspicious activity or security policy violations.
* IPS: An Intrusion Prevention System (IPS) identifies malicious traffic and blocks it from entering the organization's network.
* Hardening of Servers: The server hardening process reduces your business' attack surface and helps you guard against ransomware,
malware, and other cyberthreats.
* Access control: a data security process that enables organizations to manage who is authorized to access corporate data and resources.

Security Frameworks:

* ISO/IEC 27001:2013: Specifies a management system that is intended to bring information security under management control
and gives specific requirements.
* NIST Special Publication 800-39: Managing Information Security Risk
* NIST Special Publication 800-53 Revision 4: Security and Privacy Controls for Federal Information Systems and Organizations.
* SABSA: "methodology for developing business-driven, risk and opportunity focused Security Architectures at both enterprise and solutions level that traceably support business objectives."

Mod 3 - Access Controls

Access Control is securing against access, modification, or destruction of info by unauthorized persons/programs/devices.

Checksums or hashes are a method for ensuring data integrity. It is a string of characters that are uniquely associated with a file. When data is sent, users can check that the file hash at the origin and destination are the same to verify that the data has not been altered in transit. Hashing algorithms include MD5, SHA1, and SHA256.

The three main components to Access Control:
* Network Access: Must be restricted, protected, and monitored
* System Access: Servers, printers, or any other shared device on the network
* Data Access: Accessing and modifying files, documents, and databases / Data should be restricted, protected, and monitored

Access Control Strategies: Discretionary Access Control (DAC), Mandatory Access Control (MAC), Role Based Access Control (RBAC), Attribute Based Access Control (ABAC)

An Access Control List (ACL) determines which users and processes are allowed access.
R = Read
W = Write
X = modify/execute

AAA is a framework for applying access controls: Authentication, Authorization, and Accounting
* Authentication: Process of verifying users by their profile / Implemented through Name, Passwords, Phone numbers, and Digital signatures and certificates
* Authorization: Process of enforcing policies and access / Implemented through Time restrictions, Resource access, Restrictions, and Multiple or single access
* Accounting: Measures resources users consume / Implement through Amount of system time, Amount of data sent/received, Logged usage info, and Uses protocols like RADIUS, TACACS+, and Kerberos*
