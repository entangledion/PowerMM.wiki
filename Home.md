**PowerMM**

Welcome to the PowerMM wiki!

A Powershell-based graphical user interface utility for MineMeld. Additional functionality may be added over time.

Currently the script supports uploading the following types of indicators:

- IPv4 (IP/CIDR)
- Domain
- URL

Features:

- Rapid indicator ingestion into custom IPv4 & URL MineMeld Miners (nodes). Useful if you maintain custom firewall IP and URL blocklists in MineMeld.
- Can upload a combined list of IPV4, CIDR, Domain Name, and URL indicators to multiple miners in a single pass.
- Option to automatically create wildcard variants of uploaded domain names.
- Automatically stamps indicator descriptions with the user that uploaded it, and date stamp.
- Performs duplicate indicator check prior to upload to prevent duplication of addresses.
- Search option to spot-check the configured Output node/feed URLs for specific indicators or keywords.
- Multi-user support with shared upload history tracking if used from a mapped network drive.
- Secure storage of MM username/password credentials using built-in Powershell SecureString encryption.