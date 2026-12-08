# Active Directory Basics

Active directory is used to manage a lot of devices remotely with applied policies.
A Windows domain is a group of users and computers under the administration of a business. The goal is to centralize the administration of common components of a windows network. Everything is stocked in a single repository called Active Directory.
A domain controller is the server that runs the active directory. Active directory is used because it allows centralised identity management and it helps managing security policies.
Active Directory Domain service is a service that acts as a catalogue that stores a lot of information of all the objects that exist on the network.

User Object: It is known as security principals. It can be authenticated by the domain and assigned privileges over resources like files or printers. It can be either a person or a service.
Machine Object: Each computer that joins the AD domain is linked to a machine object. It is also considered a security principals and assigned an account with limited rights. The account is a local administrator on the computer. It follows a naming convention.
Security groups: Security groups are groups to manage access rights to resources more easily. Groups can contain both laptops and users. It is easy to manage lots of accounts as there's inheritance of privileges if a user is in a group. There are several groups created by default by Active Directory (see the windows documentation).
Organizational Units (OU) are container objects that allow to classify users and machines usually used to regroup users with the same set of policy requirements.

The difference between security groups and Organisational Units are that security groups grant permissions over resources and Organisational Units are used to apply policies.

All credentials are stored in the DOmain Controller (DC). When a user tries to authenticate, there is a request to do so. It can either be a Kerberos request or a NetNTLM request. (See AD_authentication.md).

Domain Promotion is the process of promoting a server to a domain controller. Delegation is giving specific users some control over some OUs.
We use Group policy Objects (GPO) to manage policies. GPOs can contain policies targetting either users or computers. To configure GPOs we use the Group Policy Management tool. GPOs are distributed to the network through a network share called SYSVOL (stored in the DC). Users should have a network access to synchronise GPOs.
It may take up to 4 hours to make changes. To force it we can use this command: `gpupdate /force`.
