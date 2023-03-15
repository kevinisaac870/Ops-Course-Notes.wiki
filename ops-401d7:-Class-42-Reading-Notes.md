Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.

1. Pass the Hash Attacker use Mimikatz to pass an exact hash string to log in to the target computer.
2. Pass the Ticket
3. Overpass the Hash - This passes a unique key obtained from a domain controller to impersonate a user.
4. Kerberoast Golden Ticket
5. Kerberoast Silver Ticket
6. Pass the Cache - Generally the same as Pass the Ticket, but uses saved and encrypted login data on a Mac/Linux/UNIX system.

What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.
1. Change Admin Priveleges
2. Change caching Policy
3. Turn off debugging priveleges
4. Increase local security authority 


https://www.varonis.com/blog/what-is-mimikatz