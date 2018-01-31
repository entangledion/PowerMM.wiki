**PowerMM**

Welcome to the PowerMM wiki!

A Powershell-based graphical user interface utility to quickly paste in a list of indicators and upload to MineMeld Miners. Useful if you maintain custom firewall IP and URL dynamic blocklists in MineMeld.

- Rapid indicator ingestion into custom IPv4 & URL MineMeld Miners (nodes).
- Can upload a combined list of IPv4, Domain Name, and URL indicators to multiple miners in a single pass.
- The paste indicators box will accept unstructured text and will extract valid indicators automatically.
- Option to automatically create wildcard variants of uploaded domain names.
- Automatically stamps indicator descriptions with the user that uploaded it, and date stamp.
- Performs duplicate indicator check prior to upload to prevent duplication of addresses.
- Search option to spot-check the configured Output node/feed URLs for specific indicators.
- Multi-user support with shared upload history tracking if used from a mapped network drive.
- Secure storage of MM username/password credentials using built-in Powershell SecureString encryption.