AVD has lots of its own resource types such as host pools and workspaces and the logical relationships between them vary. This page explains the main resource types that you might come across and how each relates to the others.

First we have a diagram - the numbers in (brackets) relate to the footnotes underneath:

![AVD Resources and Relationships](https://github.com/PeterSmallbone/AVD/blob/main/AVD%20Resources%20and%20Relationships.png)

(1) An application group that contains a published desktop cannot contain any other published resources and is called a desktop application group<br>
(2) In addition, application groups assigned to the same host pool must be members of the same workspace<br>
(3) A user account can be assigned to an application group either directly or via an Azure AD group; it's possible to assign no users to an application group but then it cannot service any<br>
(4) It's possible to have an empty workspace but it cannot service users<br>
(5) It's possible to have an empty host pool but it cannot service users<br>
(6) It's possible for a host pool not to have any application groups assigned to it but it cannot service users<br>
(7) The domain can be either Active Directory Domain Services or _Azure_ Active Directory Domain Services<br>

If you prefer a table, here we are - the footnote references are the same as above:

| Resource | Purpose | Logical Relationships |
| :-- | :-- | :-- |
| Published desktop | A Windows desktop environment running on AVD session host(s) and delivered to users over the network | Member of one and only one application group (1) |
| Published application | A Windows application running on AVD session host(s) and delivered to users over the network | Member of one and only one application group
| Application group | A logical grouping of published applications or a published desktop | •	Contains a published desktop (1) or one or more published applications<br>•	Assigned to one and only one host pool (2)<br>•	Member of one and only one workspace (2)<br>•	One or more Azure AD user accounts and/or groups are assigned to it (3) |
| Azure AD user account/group | Identifies the users who are permitted to launch published desktops and/or applications | •	Member of one and only one Azure Active Directory<br>•	Assigned to one or more application groups (3) |
| Azure Active Directory | Identity provider of the Azure AD user accounts/groups; these are synced with equivalent accounts in (Azure) Active Directory Domain Services | •	Contains one or more Azure AD user accounts/groups<br>•	Syncs with (Azure) Active Directory Domain Services
| (Azure) Active Directory Domain Services (7) | Identity provider of the user accounts that log onto the session hosts; these are synced with equivalent accounts in Azure Active Directory | Syncs with Azure Active Directory
| Workspace | A logical grouping of application groups | Contains one or more application groups (4) |
| Host pool | A group of identical session hosts that serve a common purpose | •	Contains one or more session hosts (5)<br>•	One or more application groups are assigned to it (6) |
| Session host | A virtual machine that hosts published desktops and/or applications | Member of one and only one host pool |

Many thanks to [Tom Hickling](https://github.com/TomHickling) for his great help with this.

_I welcome any comments or suggestions - feel free to get in touch!_