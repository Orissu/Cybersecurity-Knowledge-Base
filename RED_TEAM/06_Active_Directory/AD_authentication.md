# Active Directory Authentication

Active directory uses two protocols. Those protocols are used by users to make requests to the Domain Controller.

## Kerberos

Kerberos is the protocol used nowadays to make requests to the DC. Users who log into a service using Kerberos will be assigned tickets. Here is the process:
- First, the user sends his username and timestamp encrypted with a key derived from theur password to the Key Distribution Center (KDC).
- Then the KDC creates and sends back a Ticket Granting Ticket (TGT) that allows the user to request other tickets for other services (no need to enter credentials again)
- Along with the TGT, a session key is given and is needed for subsequent requests. The TGT is encrypted using KRBTGT's password hash.
- When the user wants to connect to a service, he uses the TGT to have a Ticket Granted Service (TGS) from the KDC that allows the connection to a specific service only.
  The TGS is encrypted with a key derived from the service owner hash. The service owner is an account that services run under.
  Finally the TGS sent to the desired service to authenticate and establish connection.

  | Key words in Kerberos | Meaning |
  | --- | --- |
  | Key Distribution Center - KDC | Service running on the DC that handles all ticket requests. It consists of the authentication service (AS) and the Ticket Granting Service (TGS) |
  | Authentication Service - AS | This service verifies user's identity and issues the TGT |
  | Ticket Granting Service - TGS | Issues service tickets for users that show a valid TGT |
  | Service Ticket - ST | A ticket that grants access to specific service, obtained by presenting a valid TGT and a TGS |
  | Service Principal Name - SPN |A unique identifier for a service instance, used by kerberos to associate a service with a specific account |
  | KRBTGT Account | A special account in AD whose password hash is used to encrypt all TGTs. Compromise of this account allows the forging of golden tickets. |

  ### Benefits:

  - Mutual authentication: Both the client and the server verify each other's identity, protecting each other against Man in the Middle attacks
  - No password transmission: Passwords and hashes are never sent over the network, only encrypted tickets and session keys are
  - Single Sign-On (SSO): once a user obtains a TGT, they can access multiple services without having to re enter credentials.
  - Delegation support: Kerveros supports delegation, allowing services to act on behalf of users to access other resources
  - Better performnce: the KDC is onlycontacted during authentication and when requesting new service tickets.
  - Time-limited Tickets: tickets have configurable lifetimes.
 
  ### Drowbacks:

    - Time synchronisation is required
    - There is a single point of failure
    - Vulnerable to aticket attacks
    - Kerberoasting: service tickets are encrypted with service accoun password hashes, which can be requested by any authenticated user and cracked offline
    - AS-REP Roasting: users with kerberos pre authentication disabled can have their password hashes extracted and cracked offline without requiring prior authentication to the domain
    - Pass-the-Ticket (PtT): valid tickets extracted from the memory and reused to authenticated as the ticket's owner
    - Overpass the Hash: an attacker with a user's NTLM Hash can request a Kerberos TGT on the user's behalf
    - Golden ticket attacks: if an attacjer obtains KRBTGT account's password hash, they can create TGS fir any user in the domain
    - Silver ticket attacks: They're forged by using a service account's password hash.
   
 ### Credential cache (ccache) files

 Kerberos stores tickets in credential cache files. Files hold the user's TGT and any service ticket they have obtained during their session.

## NetNTLM

NetNTLM is used for legacy projects and is noz replqced by Kerberos. It works like this:

the client makes an authentication request to the server and the server responds with a NTLM challenge. Using their hash and the challenge, the user creates a NTLM response and sends it to the server. Then, the server sends the challenge and the response to the Domain Controller and the DC verifies if his response with the NTLM hash is the same as the response sent from the client. If it's the same then the client is allowed to access resources.

NTLM has 2 versions: NTLMv1 (original version and not secure) and NTLMv2 (improved  version from with better cryptography but still vulnerable).

### Benefits

- Simplicity
- No time synchronisation required: NTLM doesn't depend on synchronised clocks between systems
- Fallback compatibility: reliable fallback when Kerberos authentication fails
- Workgroup support: NTLM can be used in non-domain evnironment when Kerberos is unavailable

### Drawbacks

- No mutual authentication: the client cannot veirfy the server's identity leading to Man in the Middle Attacks
- Weak cryptography: NTLM uses DES encryption, easily crackable.
- Vulnerable to relay attacks: an attacker can intercept and relay NTLM authentication to gain unauthorised access
- Pass-the-hash attacks: keep the hash to identify to other services
- slow performance.
