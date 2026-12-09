# Active Enumeration

## Host Discovery

The first thing to do is to run a subnet host discovery scan. We can use `fping` to do so. It uses ICMP requests to determine if a host is live or not. `fping` allows us to specify any number of target.
the command is `fping -agq IP/MASK`. the option `-a`specifies the systems alive, the option `-g` generates a target list from a supplied IP netmask and the option `-q`enables the quiet mode.

After that we can do a port scanning using nmap.

## Discovering Services

- port 88: Kerberos
- port 135: RPC endpoint mapper, allows lateral mouvement identification
- port 139: NetBios Session Service for file sharing
- port 389: LDAP, Lightzeight Directory Access Protocol: AD objects, users and policies enumeration
- port 445: SMB, file sharing and remote administration (abused for exploits like SMB relay attacks and credential theft)
- port 636: LDAPS, secure LDAP that can still expose AD structure if it's misconfigured.

## Listing SMB shares

We can try connecting with an anonymous connection, also known as a null session because it uses no username and no password.
There are two tools:
- smbclient: allows interactions with SMB shares. `-L` to list shares and `-N` to specify no password. the command to use it is `smbclient -L //IP -N`
- smbmap: same utility as smbclient but allows to see the permissions of the shares. To use it:`smbmap -H IP`

## Accessing SMB shares

To connect to a share: `smbclient //IP/SHARE_NAME -N` then we can list the files using `ls`and download files using `get FILE`.
If we have credentials, we can connect to the share with them using `--user=USERNAME and --password=PASSWORD` or `-U 'USERNAME%PASSWORD'`

## LDAP Enumeration

LDAP is a widely used protocol for accessing and managing directory services. LDAP helps locate and organise resources within a network, including users, groups etc... Some LDAP servers allow anonymous users to perform read-only queries.
We can test it with `ldapsearch` : `ldapsearch -x -H ldap://IP -s base`
`-x` specifies a simple authentication, `-H` specifies the LDAP server and `-s`limits the query only to the base object.
We can query user information using `ldapsearch -x -H ldap://IP -b "dc=DC" "(objectClass=person)"`

Enum4linux-ng is a tool that automates various enumeration techniques against windows systems including user enumeration. It uses RPC and SMB protocols.
`enum4linux-ng -A IP -oA results.txt`

## RPC enumeration

Microsoft Remote Procedure Call (MSRPC) is a protocol that enables a program running on one computer to request services from a program on another computer. RPC services are accessible through SMB.

## RID cycling

In AD, RID (Relative IDentifier) ranges are used to assign unique IDs to users and groups objects and are composents of security ID (SID).
RID 500 is administrator account, 501 is guest account, 512-514 are Domain Admins, Domain users and Domain guests.
User accounts start from 1000.
