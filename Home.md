# Threat Emulation Video Tutorials
In this project, we will be learning how to emulate threats using the tool Infection Monkey. In specific, we will be emulating the attacks of the Pysa/Mespinoza Ransomware group. 
## Threat Emulation
Threat emulation is the process of imitating cyber threats to discover vulnerabilities in a network and to create signatures for malicious actors. To learn more about threat emulation, follow these Videos and exercises: [Duane's Threat Emulation Course](https://docs.google.com/document/d/1wvIqOVCpvhxgDQOw9DXJuiM8I2aW6UW3DkzaslKqKH4/edit)
## [Infection Monkey](https://www.guardicore.com/infectionmonkey/)
Infection Monkey is a free and open-source tool used to simulate attacks and breaches. The tool is used for penetration testing on data centers and internal servers. Infection monkey can be used to create attack signatures as well as validate the existing security configuration of your network.
## [Pysa/Mespinoza Ransomware Group](https://www.cisa.gov/sites/default/files/publications/PYSA%20Flash.pdf)
Pysa/Mespinoza is a ransomware group that gains unauthorized access to victim networks and encrypts their data using the Pysa/Mespinoza malware. This group often gains access to the network by using phishing emails or by compromising RDP credentials. Once the group has gained access, they use open source tools to do an in-depth scan of the network for open ports and IPs. Some of the software they use includes, Mimikatz, PowerShell Empire, and Koadic. Before the ransomware is deployed, they get rid of or deactivate the antivirus that is installed. The ransomware group then moves forward and extracts as much personal information as they can before encrypting all of the data of the compromised machines. The data that is exfiltrated is used to blackmail the users and influence them to pay the ransom. 

Additional source on Pysa/Mespinoza as suggested by Duane: [MESPINOZA/PYSA RANSOMWARE](https://www.cert.ssi.gouv.fr/uploads/CERTFR-2020-CTI-003.pdf)
## How to set up our lab environment
This lab consists of a virtual router (pfSense), a DC (Windows Server), a workstation (Windows 10), and a "monkey island machine" (XUbuntu).
### Set up our Infection Monkey on our Ubuntu Server
1. Download infection monkey on the server
2. Make the Infection Monkey AppImage executable:
`chmod u+x InfectionMonkey-v1.13.0.AppImage`
3. Start Monkey Island:
`./InfectionMonkey-v1.13.0.AppImage`
### Set up our workstations
1. Infection monkey's ransomware will not encrypt your files without you specifying a folder. 
### Configure Infection Monkey
4. Access the Monkey Island web UI by opening `https://localhost:5000` with your browser.
5. On the "Choose Scenario Screen" we will be creating a custom configuration.



