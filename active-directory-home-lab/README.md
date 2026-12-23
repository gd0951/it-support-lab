# Active Directory Home Lab

[Back to the main IT support lab](../README.md)

A small Windows domain built from scratch in VirtualBox: a Windows Server 2022 domain controller, a Windows 11 client joined to the domain, users and groups, permission-controlled file shares, and Group Policy that maps network drives by group membership.

I built this to get hands-on practice with the things an IT helpdesk deals with every day: user accounts, group membership, access permissions, and "why can't I open this folder?" problems.

**Built:** 23 December 2026 | **Tools:** VirtualBox 7.2, Windows Server 2022 (evaluation), Windows 11 Enterprise (evaluation)

**Skills shown:** Active Directory, DNS, Windows Server 2022, Group Policy, share and NTFS permissions, domain join, static IP addressing, virtual networking, troubleshooting

**Result:** Sam (Sales) can open `\\DC01\Sales` and is refused on `\\DC01\HR`; Alex (HR) is the reverse. Group Policy maps `S:` or `H:` automatically by group. See [Part 4](#part-4-testing-access) and [Part 5](#part-5-group-policy).

**Contents:** [Lab design](#lab-design) | [Part 1: Domain controller](#part-1-build-the-domain-controller) | [Part 2: Users, groups and shares](#part-2-users-groups-and-shares) | [Part 3: Windows 11 client](#part-3-windows-11-client-and-domain-join) | [Part 4: Testing access](#part-4-testing-access) | [Part 5: Group Policy](#part-5-group-policy) | [Problems and fixes](#problems-i-ran-into-and-how-i-fixed-them) | [Helpdesk checklist](#how-i-would-troubleshoot-this-as-a-helpdesk-ticket)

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

```mermaid
flowchart LR
    subgraph PC["Windows PC running VirtualBox"]
        DC["DC01<br/>Domain controller for lab.local<br/>Windows Server 2022<br/>192.168.10.10"]
        CL["WIN11-01<br/>Windows 11 client<br/>192.168.10.20"]
        LAB(["labnet<br/>private internal network<br/>192.168.10.0/24"])
        NET(["NAT<br/>internet access"])
    end
    DC --- LAB
    CL --- LAB
    DC --- NET
    CL --- NET
```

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

Key screenshots are shown below. Routine ones (installers, VM settings) are in the collapsible "More screenshots" sections.

---

## Part 1: Build the domain controller

**1. Create the VM and install Windows Server 2022 (Desktop Experience).** I created `DC01` in VirtualBox, attached the evaluation ISO and installed onto the virtual disk.

<details>
<summary>More screenshots: VM and Windows Server install</summary>

<br>

<img src="01-virtualbox-dc01-vm-created.png" width="620" alt="DC01 in VirtualBox Manager">
<br><br>
<img src="02-dc01-attach-windows-server-iso.png" width="620" alt="Attaching the Windows Server ISO">
<br><br>
<img src="03-windows-server-setup-start.png" width="620" alt="Windows Server setup start">
<br><br>
<img src="04-windows-server-desktop-experience.png" width="620" alt="Desktop Experience selected">
<br><br>
<img src="05-windows-server-installation-type.png" width="620" alt="Custom installation type">
<br><br>
<img src="06-windows-server-install-location.png" width="620" alt="Install location">

</details>

**2. Give the server a fixed IP address.** A domain controller must not change address, so I set it by hand: `192.168.10.10`, subnet `255.255.255.0`, DNS pointing at itself. The NAT adapter was left on automatic.

<img src="08-dc01-static-ip-settings.png" width="620" alt="Static IP settings on DC01">

<img src="09-dc01-ipconfig-after-static-ip.png" width="620" alt="ipconfig after setting the static IP">

<details>
<summary>More screenshots: ipconfig before the change</summary>

<br>

<img src="07-dc01-ipconfig-before-static-ip.png" width="620" alt="ipconfig before the static IP">

</details>

**3. Install Active Directory Domain Services (AD DS)** from Server Manager.

<img src="11-dc01-ad-ds-installation-succeeded.png" width="620" alt="AD DS installation succeeded">

<details>
<summary>More screenshots: adding the role</summary>

<br>

<img src="10-dc01-add-ad-ds-role.png" width="620" alt="Adding the AD DS role">

</details>

**4. Promote the server to a domain controller** for a new forest, `lab.local`, with the DNS server and Global Catalog options ticked.

<img src="12-dc01-domain-controller-options.png" width="620" alt="Domain controller options">

<img src="14-dc01-server-manager-ad-ds-dns.png" width="620" alt="AD DS and DNS showing in Server Manager">

<details>
<summary>More screenshots: prerequisites check</summary>

<br>

<img src="13-dc01-prerequisites-check-passed.png" width="620" alt="Prerequisites check passed">

</details>

---

## Part 2: Users, groups and shares

**5. Create an OU, users and groups** in Active Directory Users and Computers: the `Staff` OU, users Priya Shah, Sam Taylor and Alex Hunter, and groups `Sales` (Priya, Sam) and `HR` (Alex).

<img src="17-dc01-staff-ou-users-and-groups.png" width="620" alt="Users and groups in the Staff OU">

<img src="18-dc01-sales-group-members.png" width="620" alt="Sales group members">

<img src="19-dc01-hr-group-members.png" width="620" alt="HR group members">

*This HR screenshot was taken before the server froze and was reset. When I tested the shares later, Alex was no longer in the group, so I added him again (see the problems table below).*

<details>
<summary>More screenshots: Active Directory Users and Computers</summary>

<br>

<img src="15-dc01-active-directory-users-and-computers.png" width="620" alt="Active Directory Users and Computers">
<br><br>
<img src="16-dc01-staff-ou-users-created.png" width="620" alt="Users created in the Staff OU">

</details>

**6. Create the shared folders** `C:\Shares\Sales` and `C:\Shares\HR`.

<details>
<summary>More screenshots: the folders</summary>

<br>

<img src="20-dc01-shares-folders-created.png" width="620" alt="The Shares folder with HR and Sales">

</details>

**7. Set permissions on each share.** Two layers apply, and the stricter one wins:
- **Share permissions:** `Everyone` removed, only the matching group added with Full Control.
- **NTFS (Security tab) permissions:** only the matching group added with Modify.

<img src="21-dc01-sales-share-permissions.png" width="620" alt="Sales share permissions">

<img src="22-dc01-hr-share-permissions.png" width="620" alt="HR share permissions">

<img src="23-dc01-sales-folder-ntfs-security.png" width="620" alt="Sales NTFS permissions">

<img src="24-dc01-hr-folder-ntfs-security.png" width="620" alt="HR NTFS permissions">

---

## Part 3: Windows 11 client and domain join

**8. Create the Windows 11 VM** (`WIN11-01`) with the same two adapters: Adapter 1 on `labnet` and Adapter 2 on NAT. Then install Windows 11 Enterprise (evaluation).

<img src="26-win11-01-network-adapter1-labnet.png" width="620" alt="WIN11-01 adapter 1 on the labnet internal network">

<details>
<summary>More screenshots: Windows 11 VM settings and setup</summary>

<br>

<img src="25-win11-01-vm-system-settings.png" width="620" alt="WIN11-01 system settings">
<br><br>
<img src="27-win11-01-network-adapter2-nat.png" width="620" alt="WIN11-01 adapter 2 on NAT">
<br><br>
<img src="28-win11-01-setup-ready-to-install.png" width="620" alt="Windows 11 setup ready to install">

</details>

**9. Set the client's lab adapter** to `192.168.10.20/24` with DNS `192.168.10.10`. Two network adapters means two connections, so I identified the lab one by its MAC address and left the NAT one alone.

<details>
<summary>More screenshots: the lab adapter</summary>

<br>

<img src="29-win11-01-labnet-adapter-status.png" width="620" alt="WIN11-01 lab adapter status">

</details>

**10. Test connectivity to DC01, then join the domain.**

<img src="30-win11-01-ping-dc01-success.png" width="620" alt="Ping to DC01 succeeds">

<img src="31-win11-01-welcome-to-lab-local-domain.png" width="620" alt="Welcome to the lab.local domain">

---

## Part 4: Testing access

I signed in to the client as a Sales user and an HR user, and tried both shares each time.

| Signed in as | `\\DC01\Sales` | `\\DC01\HR` |
|---|---|---|
| Sam Taylor (Sales) | Opens, can create files | Access denied |
| Alex Hunter (HR) | Access denied | Opens, can create files |

<img src="32-sam-opens-sales-share.png" width="620" alt="Sam opens the Sales share">

<img src="33-sam-creates-file-in-sales.png" width="620" alt="Sam creates a file in Sales">

<img src="34-sam-denied-hr-share.png" width="620" alt="Sam is denied access to HR">

<img src="35-alex-creates-file-in-hr.png" width="620" alt="Alex creates a file in HR">

<img src="36-alex-denied-sales-share.png" width="620" alt="Alex is denied access to Sales">

---

## Part 5: Group Policy

I created a GPO called **Map Drives**, linked to the `Staff` OU. It uses Drive Maps under User Configuration > Preferences, with item-level targeting so each person only gets the drive for their own group:
- `S:` maps to `\\DC01\Sales` for members of **Sales**
- `H:` maps to `\\DC01\HR` for members of **HR**

<img src="38-gpo-drive-maps-sales-and-hr.png" width="620" alt="Drive maps for Sales and HR in the GPO">

On the client I ran `gpupdate /force`, then signed out and back in. Drive maps apply at login, so the sign-out was needed.

**Result:** Alex sees only `H:`, and Sam sees only `S:`.

<img src="40-alex-gets-h-drive.png" width="620" alt="Alex has the H: drive">

<img src="41-sam-gets-s-drive.png" width="620" alt="Sam has the S: drive">

<details>
<summary>More screenshots: Group Policy editor and gpupdate</summary>

<br>

<img src="37-gpo-map-drives-editor.png" width="620" alt="Group Policy editor for Map Drives">
<br><br>
<img src="39-win11-01-gpupdate-success.png" width="620" alt="gpupdate completed successfully">

</details>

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

## How I would troubleshoot this as a helpdesk ticket

This is the order I would check things in, based on what I ran into in this lab.

**"I can't open the shared folder"**
1. Is the user in the right group? (Active Directory Users and Computers > the group > Members)
2. Does the share's permission list include the group? (folder Properties > Sharing > Advanced Sharing > Permissions)
3. Does the folder's Security tab (NTFS) include the group? Both layers must allow access, and the stricter one wins.
4. Has the user signed out and back in since being added to the group? Membership is only read at sign-in.
5. Can the PC reach the server? Try `ping` to the server, and check the PC's DNS points at the domain controller.

**"My mapped drive is missing"**
1. Run `gpupdate /force`, then sign out and back in, because drive maps apply at login.
2. Check the user is in the group the policy targets. `gpresult /r` lists the policies that were applied.

## Skills practised

Active Directory, DNS, static IP addressing, Windows Server administration, user and group management, share and NTFS permissions, Group Policy, domain join, virtual networking, and troubleshooting across VMs.

## Notes

- Both operating systems are Microsoft evaluation versions, used for learning only.
- Passwords are not shown in the screenshots. The lab accounts exist only inside the lab network.
