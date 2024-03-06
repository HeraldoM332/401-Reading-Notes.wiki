# Why is this important?

Mimikatz is important to understand because it is a tool that can get access to networks, systems, or apps by stealing passwords from the RAM

## Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.

1. Pass-the-hash

2. Pass-the-ticket -  Provides functionality for a user to pass a Kerberos ticket to another computer and log in with that user’s ticket.

3. Overpass-the-hash (pass-the-key)

4. Kerberoast golden tickets

5. Kerberoast silver tickets - Takes advantage of a feature in Windows that makes it easy for you to use services on the network. Kerberos grants a user a ticket-granting server (TGS) ticket, and a user can use that ticket to authentic to service accounts on the network. 

6. Pass-the-cache


## What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.

1. Restrict admin privileges

2. Disable password-caching -  Mimikatz can then gain access to these cached passwords, which is why it’s important to change your default settings to cache zero recent passwords

3. Turn off debug privileges - Turning off debugging privileges on machines is a best practice to safeguard your system against mimikatz

4. Configure additional local security authority (LSA) protection

## Things I want to know more about:

I want to know more about Mimikatz creation and the creator

## Resources:

https://www.varonis.com/blog/what-is-mimikatz