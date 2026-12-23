# Active Directory Home Lab

A small Windows domain built from scratch in VirtualBox: a Windows Server 2022 domain controller, a Windows 11 client joined to the domain, users and groups, permission-controlled file shares, and Group Policy that maps network drives by group membership.

I built this to get hands-on practice with the things an IT helpdesk deals with every day: user accounts, group membership, access permissions, and "why can't I open this folder?" problems.

**Built:** 23 December 2026 | **Tools:** VirtualBox 7.2, Windows Server 2022 (evaluation), Windows 11 Enterprise (evaluation)

---

## What the lab covers

| Area | What I did |
|---|---|
| Virtualisation | Created two VMs in VirtualBox on a private internal network |
| Windows Server | Installed Windows Server 2022, set a static IP, renamed the server `DC01` |
| Active Directory | Installed AD DS and DNS, promoted DC01 to a domain controller for `lab.local` |
| Users and groups | Created an OU (`Staff`), three users and two security groups (`Sales`, `HR`) |
| File shares | Created `Sales` and `HR` shares with share permissions and NTFS permissions |
| Domain join | Joined a Windows 11 VM to the domain and signed in as domain users |
| Testing | Checked each user can open their own share and is refused on the other |
| Group Policy | Mapped drives automatically: `S:` for Sales, `H:` for HR |

## Lab design

| | DC01 (server) | WIN11-01 (client) |
|---|---|---|
| OS | Windows Server 2022 Standard (evaluation, Desktop Experience) | Windows 11 Enterprise (evaluation) |
| Resources | 4 GB RAM, 2 CPUs, 50 GB disk | 4 GB RAM, 2 CPUs, 64 GB disk |
| Lab network (`labnet`) | `192.168.10.10/24`, DNS `192.168.10.10` | `192.168.10.20/24`, DNS `192.168.10.10` |
| Internet | Second adapter on NAT | Second adapter on NAT |

- **Domain:** `lab.local` (NetBIOS name `LAB`)
- **Network:** each VM has two adapters. Adapter 1 is a VirtualBox Internal Network called `labnet`, which only the two VMs can see. Adapter 2 is NAT for internet access.
- **Why DNS points at DC01:** domain computers find the domain controller through DNS, so the client's DNS server must be the DC.

**Users and groups**

| User | Group | Share they should reach |
|---|---|---|
| Priya Shah | Sales | `\\DC01\Sales` |
| Sam Taylor | Sales | `\\DC01\Sales` |
| Alex Hunter | HR | `\\DC01\HR` |

---

## Part 1: Build the domain controller

**1. Create the VM and attach the Windows Server ISO**

![DC01 in VirtualBox Manager](images/01-virtualbox-dc01-vm-created.png)
![Attaching the Windows Server ISO](images/02-dc01-attach-windows-server-iso.png)

**2. Install Windows Server 2022 (Desktop Experience)**

![Windows Server setup](images/03-windows-server-setup-start.png)
![Desktop Experience selected](images/04-windows-server-desktop-experience.png)
![Custom installation](images/05-windows-server-installation-type.png)
![Install location](images/06-windows-server-install-location.png)

**3. Give the server a fixed IP address.** A domain controller must not change address, so I set it by hand: `192.168.10.10`, subnet `255.255.255.0`, DNS pointing at itself. The NAT adapter was left on automatic.

![ipconfig before](images/07-dc01-ipconfig-before-static-ip.png)
![Static IP settings](images/08-dc01-static-ip-settings.png)
![ipconfig after](images/09-dc01-ipconfig-after-static-ip.png)

**4. Install Active Directory Domain Services**

![Add AD DS role](images/10-dc01-add-ad-ds-role.png)
![AD DS installed](images/11-dc01-ad-ds-installation-succeeded.png)

**5. Promote the server to a domain controller** for a new forest, `lab.local`, with DNS and Global Catalog enabled.

![Domain controller options](images/12-dc01-domain-controller-options.png)
![Prerequisites check passed](images/13-dc01-prerequisites-check-passed.png)
![AD DS and DNS in Server Manager](images/14-dc01-server-manager-ad-ds-dns.png)

---

## Part 2: Users, groups and shares

**6. Create an OU, users and groups** in Active Directory Users and Computers.

![ADUC](images/15-dc01-active-directory-users-and-computers.png)
![Users created in the Staff OU](images/16-dc01-staff-ou-users-created.png)
![Users and groups in Staff](images/17-dc01-staff-ou-users-and-groups.png)
![Sales members](images/18-dc01-sales-group-members.png)
![HR members](images/19-dc01-hr-group-members.png)

**7. Create the shared folders** `C:\Shares\Sales` and `C:\Shares\HR`.

![Shares folder](images/20-dc01-shares-folders-created.png)

**8. Set permissions on each share.** Two layers apply, and the stricter one wins:
- **Share permissions:** `Everyone` removed, only the matching group added with Full Control.
- **NTFS (Security tab) permissions:** only the matching group added with Modify.

![Sales share permissions](images/21-dc01-sales-share-permissions.png)
![HR share permissions](images/22-dc01-hr-share-permissions.png)
![Sales NTFS permissions](images/23-dc01-sales-folder-ntfs-security.png)
![HR NTFS permissions](images/24-dc01-hr-folder-ntfs-security.png)

---

## Part 3: Windows 11 client and domain join

**9. Create the Windows 11 VM** with the same two adapters (`labnet` and NAT), then install Windows 11 Enterprise (evaluation).

![WIN11-01 system settings](images/25-win11-01-vm-system-settings.png)
![Adapter 1: labnet](images/26-win11-01-network-adapter1-labnet.png)
![Adapter 2: NAT](images/27-win11-01-network-adapter2-nat.png)
![Windows 11 setup](images/28-win11-01-setup-ready-to-install.png)

**10. Set the client's lab adapter** to `192.168.10.20/24` with DNS `192.168.10.10`. Two network adapters means two connections, so I identified the lab one by its MAC address and left the NAT one alone.

![Lab adapter status](images/29-win11-01-labnet-adapter-status.png)

**11. Test connectivity to DC01, then join the domain**

![Ping DC01](images/30-win11-01-ping-dc01-success.png)
![Welcome to lab.local](images/31-win11-01-welcome-to-lab-local-domain.png)

---

## Part 4: Testing access

I signed in to the client as a Sales user and an HR user, and tried both shares each time.

| Signed in as | `\\DC01\Sales` | `\\DC01\HR` |
|---|---|---|
| Sam Taylor (Sales) | Opens, can create files | Access denied |
| Alex Hunter (HR) | Access denied | Opens, can create files |

![Sam opens Sales](images/32-sam-opens-sales-share.png)
![Sam creates a file in Sales](images/33-sam-creates-file-in-sales.png)
![Sam denied on HR](images/34-sam-denied-hr-share.png)
![Alex creates a file in HR](images/35-alex-creates-file-in-hr.png)
![Alex denied on Sales](images/36-alex-denied-sales-share.png)

---

## Part 5: Group Policy

I created a GPO called **Map Drives**, linked to the `Staff` OU. It uses Drive Maps under User Configuration > Preferences, with item-level targeting so each person only gets the drive for their own group:
- `S:` maps to `\\DC01\Sales` for members of **Sales**
- `H:` maps to `\\DC01\HR` for members of **HR**

![Group Policy editor](images/37-gpo-map-drives-editor.png)
![Drive maps for Sales and HR](images/38-gpo-drive-maps-sales-and-hr.png)

On the client I ran `gpupdate /force`, signed out and back in. Drive maps apply at login, so the sign-out was needed.

![gpupdate](images/39-win11-01-gpupdate-success.png)

**Result:** Alex sees only `H:`, and Sam sees only `S:`.

![Alex gets H:](images/40-alex-gets-h-drive.png)
![Sam gets S:](images/41-sam-gets-s-drive.png)

---

## Problems I ran into and how I fixed them

| Problem | Cause | Fix |
|---|---|---|
| Server ISO showed as "Inaccessible" in VirtualBox | VirtualBox held a stale file path | Re-selected the ISO under Settings > Storage |
| Server install kept returning to "Press any key to boot from CD or DVD" | Boot order tried the disc before the disk | Hard disk first in Settings > System, floppy unticked |
| Virtual disk had leftover partitions at the install step | An earlier install attempt had crashed | Deleted the old partitions and installed on the unallocated space |
| Ctrl+Alt+Del opened the host PC's menu | The host captures the key combination | Used Input > Keyboard > Insert Ctrl-Alt-Del in VirtualBox |
| `HR` folder missing after the server froze and was reset | Server froze mid-setup and was reset | Recreated the folder, share and permissions |
| Windows 11 VM sat on a black screen after first start | The VM was waiting at the "press any key to boot from CD or DVD" prompt | Pressed a key when the prompt appeared, and Windows setup then started |
| Alex could not open `\\DC01\HR` | When I tested, Alex was not a member of the HR group | Re-added him to HR in Active Directory, then signed out and back in so the new group took effect |

**Main lesson:** group membership is read when a user signs in, so adding someone to a group does not help until they sign out and in again.

## Skills practised

Active Directory, DNS, static IP addressing, Windows Server administration, user and group management, share and NTFS permissions, Group Policy, domain join, virtual networking, and troubleshooting across VMs.

## Notes

- Both operating systems are Microsoft evaluation versions, used for learning only.
- Passwords are not shown in the screenshots. The lab accounts exist only inside the lab network.
