# Week 1 (01/16-01/22)
## Overview
Following introductions, this week was primarily focused on understanding the rules of engagement and the responsibilities of penetration testers. After developing rules of engagement, we began discussing passive reconnaissance and the attack methodology.
## Points of interest
### Definition of penetration testing
Penetration testing is “defined as a legal and authorized attempt to locate and successfully exploit computer systems for the purpose of making those systems more secure” - Engebretson
### How does penetration testing relate to other forms of security assessments?
Penetration testing and vulnerability scanning are terms that are often used interchangeably, however, they don't mean the same thing. Penetration testing can include vulnerability scanning, but also includes actually exploiting the vulnerability and attackers are usually not trying to evade detection.
### Transparent vs. Opaque Box Testing
Transparent A.K.A white/open box means the environment is known or partially known by testers--they may have documentation from sysadmins or even prior knowledge of the environment. 
 
Opaque A.K.A. black/closed box means that the environment is unknown by testers--there's no telling how the environment looks and this is intended to closely simulate the attacker's perspective. 
### Penetration testers vs. malicious attackers
* Pen testers have a series of legal protections for their work--so do the organizations that are being tested.
* Involved parties must follow the rules of engagement that are established prior to testing.
### Penetration testing phases:
### 1. Reconnaissance: ID potential targets, **no environment interaction yet**
* Passive recon is largely composed of OSINT (open source intelligence) since there shouldn't be any direct interactions with the network until you move into the later stages of the attack process.
* Active recon entails interacting directly with the target (permission is needed to do this)
* The goal of recon is to gather information about the network, including targets, security systems, employees, and 3rd-party service providers
 
Some helpful resources:
* Domain Registration (Internet Corporation for Assigned Names and Numbers (ICANN) may have contact names, addresses, and nameserver information)
* IP Address Registration (Internet Assigned Numbers Association (IANA) has five regions: AfriNIC (Africa), APNIC (Asia/Pacific), ARIN (North America), LACNIC (Latin America & Caribbean), RIPE (Europe, Middle East, Central Asia)
* Google Dorking is a popular passive recon approach
* Shodan is another useful tool for recon
* Additional tools: The Harvester, Netcraft, Metagoofil
### 2. Scanning: Searching for "live hosts", i.e.  web apps, databases, and identifying vulnerabilities (ex. misconfigurations, unpatched vulns)
### 3. Exploitation: Attempt to exploit vulnerabilities found during the scanning
### 4. Post-exploitation & Maintaining Access: Privilege escalation, pivoting, etc.
### 5. Reporting: Generating reports for organizations following test(s)


