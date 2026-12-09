# Active Directory Breaching 

## What is AD Breaching?

AD Breaching is the process of obtaining an initial set of AD credentials when starting from scratch. It is the first phase of any AD attack chain.

Breaching --> Enumeration --> Exploitation --> Lateral mouvement (with internal reconnaissance and maintaning persistence) --> Persistence

Even the most basic domain account gives a lot of information.
The AD attack surface consists of the following ports:
- SMB port 445
- LDAP port 389 and LDAPS port 636
- HTTP/HTTPs
- Kerberos port 88
- DNS port 53

When starting an attack on a AD domain, there are two starting position:
- unauthenticated (black-box): we have network access but no valid credentials
- authenticated (grey-box): we already have a valid set of low-privileged credentials.

Before attacking, we perform OSINT to get the most information possible regarding the target. We need to gather usernames to find the username's format used. Once the format is found, we can generate a list of potential usernames.
We can then use kerbrute to validate which username actually exists or not. kerbrute works by exploiting the Kerberos pre-authentication behaviour. When we send an authentication service request (AS-REQ) for a username, the KDC responds differently depending on whether the account exists or not.
If the account exists, the KDC requests pre-authentication confirming that the account is valid
If the account doesn't exist, the KDC returns a KDC_ERR_C_PRINCIPAL_UNKNOWN error.

Tip: username enumeration via kerberos doesn't trigger account lockouts but generates windows event IDs 4768.

To enumerate usernames we can use the kerbrute command `kerbrute userenum -d DOMAIN --dc IP WORDLIST`
All valid usernames become potential targets. 
DNS enumeration is worth doing to identify key services in the AD environment (DNS is the backbone of AD).

## Credentials discovery

One of the most effecitve way to obtain initial credentials is to look for them in places where developers and administrators have inadvertently left them such as GIT repos, CI/CD platforms etc...
Git allows the users to see previous versions of files that may contain passwords or credentials. Config files can also contain credentials like .env files or config.php files.
To search in Git we can use the command `git log -p | grep -i "password\ | secret\ | token\ | key\ | credential" `

## Password spraying VS Brute force

Bruteforcing targets a slingle account and attempts many passwords against it. It can trigger lockouts.
Password Spraying: we test a single password against many accounts before moving on to the next password.

## Netexec

Netexec is a powerful network exploitation tool. It supports authentication testing across multiple protocols (SMB, LDAP, WinRM, RDP, MSSQL...)
We can use this tool to do some password spraying: `nxc smb IP -u users_to_spray.txt -p PASSWORD_TO_TEST --continue-on-success`

## Coercion attacks

Instead of searching for credentials or spraying passwords, coercion attacks tricks a device or a user into sending authentication materials to an attacker controlled listener.

## LDAP Passback attack

Lots of network devices such as printrers integrate with AD via LDAP. The device stores a set of LDAP credentials that it uses to bind to the DC and perform directory queries.
LDAP passback attacks exploit this by redirecting the device LDAP's connection to an attacker controlled listener.
The attack flow is:
- Access the device's web-based administrator interface.
- Navigate to the LDAP configuration page
- Replace the legitimate LDAP server IP address with the attacker's machine IP address
- Trigger a connection test
- The device sends stored LDAP credentials to our listener

## What is file-based coercion

Instead of reconfiguring a device, we place a specially crafted file on a writable network share. When a user browses that share using windows explorer, the OS automatically attempts to render the file's icon.
If the icon path points to a UNC path on our attacker machine, windows will follow that path and send the browsing user's NTLMv2 hash to our listener, all without the user opening or clicking the file.
