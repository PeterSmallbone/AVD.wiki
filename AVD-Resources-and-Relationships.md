# Update 2022-01-04: This page has now been rolled into [Microsoft's official AVD documentation](https://docs.microsoft.com/en-us/azure/architecture/example-scenario/wvd/windows-virtual-desktop#relationships-between-key-logical-components).

AVD has lots of its own resource types such as host pools and workspaces and the logical relationships between them vary. This page explains the main resource types that you might come across and how each relates to the others.

First we have a diagram - the numbers in (brackets) relate to the footnotes underneath:

![AVD Resources and Relationships](https://github.com/PeterSmallbone/AVD/blob/main/AVD%20Resources%20and%20Relationships.png)

(1) An application group that contains a published desktop cannot contain any other published resources and is called a desktop application group.<br>
(2) In addition, application groups assigned to the same host pool must be members of the same workspace.<br>
(3) A user account can be assigned to an application group either directly or via an Azure AD group; it's possible to assign no users to an application group but then it cannot service any.<br>
(4) It's possible to have an empty workspace but it cannot service users.<br>
(5) It's possible to have an empty host pool but it cannot service users.<br>
(6) It's possible for a host pool not to have any application groups assigned to it but it cannot service users.<br><br>
(7) **AAD** ([Azure Active Directory](https://docs.microsoft.com/en-gb/azure/active-directory/fundamentals/active-directory-whatis)) is required for AVD. This is because **AAD** user accounts and groups must always be used to assign users to AVD application groups. **AAD** is also used to authenticate users into the AVD service. AVD session hosts can also be [members](https://docs.microsoft.com/en-us/azure/virtual-desktop/deploy-azure-ad-joined-vm) of an **AAD** domain and in this situation the AVD published applications and desktop sessions will also be launched and run (not just assigned) using **AAD** accounts.<br><br>

(7 cont.) Alternatively AVD session hosts can be members of an **AD DS** ([Active Directory Domain Services](https://docs.microsoft.com/en-us/windows-server/identity/ad-ds/active-directory-domain-services)) domain and in this situation the AVD published applications and desktop sessions will be launched and run (but not assigned) using **AD DS** accounts. To reduce user and administrative overheads **AD DS** can be synchronized with **AAD** using [Azure AD Connect](https://docs.microsoft.com/en-us/azure/active-directory/hybrid/whatis-azure-ad-connect).<br><br>

(7 cont.) Finally AVD session hosts can, instead, be members of an **AAD DS** ([**Azure** Active Directory Domain Services](https://docs.microsoft.com/en-gb/azure/active-directory-domain-services/)) domain and in this situation the AVD published applications and desktop sessions will be launched and run (but not assigned) using **AAD DS** accounts. **AAD** is [automatically synchronized](https://docs.microsoft.com/en-us/azure/active-directory-domain-services/synchronization) with **AAD DS**, one way from **AAD** to **AAD DS** only.<br><br>

If you prefer a table, here we are - the numbers in (brackets) also refer to the footnotes above:

| Resource | Purpose | Logical Relationships |
| :-- | :-- | :-- |
| Published desktop | A Windows desktop environment running on AVD session host(s) and delivered to users over the network | Member of one and only one application group (1) |
| Published application | A Windows application running on AVD session host(s) and delivered to users over the network | Member of one and only one application group
| Application group | A logical grouping of published applications or a published desktop | •	Contains a published desktop (1) or one or more published applications<br>•	Assigned to one and only one host pool (2)<br>•	Member of one and only one workspace (2)<br>•	One or more Azure AD user accounts and/or groups are assigned to it (3) |
| Azure AD user account/group | Identifies the users who are permitted to launch published desktops and/or applications | •	Member of one and only one Azure Active Directory<br>•	Assigned to one or more application groups (3) |
| AAD (Azure Active Directory) (7) | •	Identity provider | •	Contains one or more user accounts/groups that must be used to assign users to application groups and may also be used to log onto the session hosts<br>•	Can hold the memberships of the session hosts<br>•	Can be synchronized with AD DS or AAD DS |
| AD DS (Active Directory Domain Services) (7) | •	Identity and directory services provider | •	Contains one or more user accounts/groups that may be used to log onto the session hosts<br>•	Can hold the memberships of the session hosts<br>•	Can be synchronized with AAD |
| AAD DS (Azure Active Directory Domain Services) (7) | •	PaaS-based identity and directory services provider | •	Contains one or more user accounts/groups that may be used to log onto the session hosts<br>•	Can hold the memberships of the session hosts<br>•	Synchronized with AAD |
| Workspace | A logical grouping of application groups | Contains one or more application groups (4) |
| Host pool | A group of identical session hosts that serve a common purpose | •	Contains one or more session hosts (5)<br>•	One or more application groups are assigned to it (6) |
| Session host | A virtual machine that hosts published desktops and/or applications | Member of one and only one host pool |

Many thanks to [Tom Hickling](https://github.com/TomHickling) for his great help with this.

_I welcome any comments or suggestions - feel free to get in touch!_