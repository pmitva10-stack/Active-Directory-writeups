# Active-Directory-writeups
# Attacktive Directory — TryHackMe

**Category:** Active Directory  
**Platform:** TryHackMe  

## 1. Vulnerability / Techniques

This room focuses on identifying and exploiting weaknesses in an Active Directory environment.

The major techniques explored include:

- SMB enumeration
- Kerberos username enumeration
- AS-REP Roasting
- Kerberoasting
- Password hash extraction and cracking
- Credential discovery and validation
- Active Directory privilege escalation

## 2. What I Did

During this room, I performed the following activities:

1. **Network Enumeration**
   - Used Nmap to identify open ports and running services.
   - Investigated SMB services and available information.

2. **SMB Enumeration**
   - Explored SMB shares and learned how exposed network resources can reveal useful information.

3. **Kerberos Enumeration**
   - Used Kerbrute to enumerate valid domain usernames.
   - Identified notable accounts, including `svc-admin` and `backup`.

4. **AS-REP Roasting**
   - Explored accounts that do not require Kerberos pre-authentication.
   - Retrieved and worked with AS-REP hashes.

5. **Kerberoasting**
   - Investigated Service Principal Names (SPNs).
   - Learned how service account tickets can be requested and analyzed offline.

6. **Credential Discovery**
   - Used password-cracking techniques to recover credentials from captured hashes.
   - Investigated discovered credentials and their relevance to the domain.

7. **Privilege Escalation**
   - Explored how account privileges and Active Directory misconfigurations can lead to elevated access.
   - Completed the remaining room tasks and verified the findings.

## 3. Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Network and service enumeration |
| Enum4linux | SMB enumeration |
| SMBClient | SMB share interaction |
| Kerbrute | Kerberos username enumeration |
| Impacket | Active Directory and Kerberos operations |
| John the Ripper | Password hash cracking |
| Kali Linux | Testing environment |

## 4. What I Learned

- How Active Directory organizes users, computers, and domain resources.
- How Kerberos authentication works.
- The difference between AS-REP Roasting and Kerberoasting.
- Why service accounts and SPNs can introduce security risks.
- How SMB enumeration helps identify exposed information.
- How weak passwords can compromise domain accounts.
- How credential discovery can contribute to privilege escalation.
- Why least privilege and secure account configurations are important.

## 5. Key Takeaways

This room helped me understand how multiple small weaknesses in an Active Directory environment can combine to create a larger security risk.

I gained practical experience with Windows domain enumeration, Kerberos attacks, credential discovery, and privilege escalation.

It was an important step in moving from basic Windows and networking concepts toward practical Active Directory security.

---

**Status:** Completed  
**Platform:** TryHackMe  
**Learning Focus:** Active Directory Security and Enumeration

*This writeup documents my learning experience in an authorized TryHackMe lab.*
