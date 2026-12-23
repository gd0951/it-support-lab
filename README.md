# Gurtaj Deol - IT Support Lab

**1st line IT support / service desk portfolio** | South East London | Looking for 1st line roles in London

**Currently:** IT Buddy volunteer (1st line support) at Bexley Library | CompTIA A+ in progress | Computer Science Foundation Year, 2:1 (University of East London)

**Jump to:** [Featured project](#featured-project-active-directory-home-lab) | [Ticket summary](#helpdesk-tickets-at-a-glance) | [Skills](#skills-shown) | [Scenarios 1 to 6](#scenario-1-account-disabled-sarah-jenkins)

A hands-on lab where I work through realistic helpdesk tickets from start to finish: investigate, fix, document and prove it with screenshots. Tools used: **Active Directory, Group Policy, Microsoft Entra ID, Jira Service Management, Azure networking, Windows Firewall and Windows 11 device troubleshooting.**

## Featured project: Active Directory home lab

**A Windows domain built from scratch in VirtualBox.** A Windows Server 2022 domain controller, a Windows 11 client joined to the domain, users and groups, shared folders locked down by group, and Group Policy that maps drives automatically. I tested it by signing in as different users and documented every step with screenshots.

| What I built | What I checked |
|---|---|
| Domain controller for `lab.local` with Active Directory and DNS (Windows Server 2022) | AD DS and DNS running in Server Manager; the Windows 11 client joined the domain and signed in as domain users |
| An OU, three users and two groups (Sales and HR) | Group membership in Active Directory Users and Computers |
| `Sales` and `HR` shared folders with share and NTFS permissions | Sam (Sales) opens Sales and is refused on HR; Alex (HR) is the reverse |
| Group Policy drive maps | Sam gets `S:` only and Alex gets `H:` only |

**Problems fixed along the way:** VM boot loops, IP and DNS settings, and a user who was missing from a group (group changes only apply after signing out and back in).  
**Scope:** evaluation copies of Windows on a private lab network. DHCP is not part of this lab.

**[Read the full write-up: setup steps, 41 screenshots, problems and fixes, and a helpdesk troubleshooting checklist](active-directory-home-lab/README.md)**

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

<details>
<summary><b>View evidence</b></summary>

**Same user, two shares:** Sam (Sales) can open the Sales share but is refused on HR.  
![Sam opens the Sales share](active-directory-home-lab/32-sam-opens-sales-share.png)  
![Sam is denied access to the HR share](active-directory-home-lab/34-sam-denied-hr-share.png)

**Group Policy:** the drive maps, and the drive each user ended up with.  
![Drive maps for Sales and HR](active-directory-home-lab/38-gpo-drive-maps-sales-and-hr.png)  
![Sam has the S: drive](active-directory-home-lab/41-sam-gets-s-drive.png)  
![Alex has the H: drive](active-directory-home-lab/40-alex-gets-h-drive.png)

</details>

---

## Helpdesk tickets at a glance

| # | Ticket | Tools | Result |
|---|--------|-------|--------|
| [1](#scenario-1-account-disabled-sarah-jenkins) | Account disabled (Sarah Jenkins) | Active Directory, Jira | Account re-enabled, login confirmed |
| [2](#scenario-2-password-reset-daniel-carter) | Password reset (Daniel Carter) | Active Directory, Jira | Password reset, must change at next logon |
| [3](#scenario-3-account-disabled-emma-singh) | Account disabled (Emma Singh) | Active Directory, Jira | Account re-enabled, login confirmed |
| [4](#scenario-4-azure-vms-cannot-ping-each-other) | Azure VMs could not ping each other | Azure VNets, Windows Firewall | Overlapping IP ranges fixed, ICMP rule enabled |
| [5](#scenario-5-printer-offline-sarah-patel) | Printer offline (Sarah Patel) | HP Easy Start, HP Smart, Jira | Drivers installed, test print passed, ticket resolved |
| [6](#scenario-6-entra-id-password-reset-daniel-carter) | Cloud password reset (Daniel Carter) | Microsoft Entra ID | Users and group created, admin reset confirmed in audit log |

## Skills shown

| Area | What I did |
|------|-----------|
| Active Directory | Enabled disabled accounts and reset passwords (Scenarios 1 to 3) |
| Windows Server | Built a domain controller with DNS, joined a Windows 11 client to the domain, set up shared folders with share and NTFS permissions, and mapped drives with Group Policy ([featured project](#featured-project-active-directory-home-lab)) |
| Microsoft Entra ID | Created users and a group, did an admin password reset, checked the audit log (Scenario 6) |
| Ticketing | Handled tickets in Jira Service Management: customer replies, internal notes, resolving tickets (Scenarios 1 to 3 and 5) |
| Azure networking | Virtual networks, IP address ranges, the VNet peering overlap error, VM deployment (Scenario 4) |
| Windows Firewall | Enabled one specific ICMP rule instead of turning the firewall off (Scenario 4) |
| Device troubleshooting | Windows 11 printer drivers and setup using the manufacturer tools (Scenario 5) |
| Documentation | Issue, investigation, resolution and screenshot evidence for every ticket |

---

## Scenario 1: Account disabled (Sarah Jenkins)
**Issue:** User unable to log in due to account being disabled.  
**Resolution:** Re-enabled the user account and verified login access.  
**Note:** The Active Directory display name in the evidence screenshot appears as "Sarah SJ. Jacobs". It is the same account as Sarah Jenkins in the ticket.

<details>
<summary><b>View evidence</b></summary>

![Sarah Jenkins AD Enabled](screenshots/Sarah%20Jenkins%20AD%20account%20enabled.png)  
![Sarah Jenkins Jira](screenshots/Sarah%20Jenkins%20Jira%20Image%20.png)

</details>

---

## Scenario 2: Password reset (Daniel Carter)
**Issue:** User unable to log in due to password issues.  
**Investigation:** Accessed Active Directory and located the user account.  
**Resolution:** Performed a password reset and confirmed access.  
**Security note:** Identity verified (simulated) before the reset. The temporary password was shared through a secure channel, not written in the ticket, and the user must change it at next logon.

<details>
<summary><b>View evidence</b></summary>

![Daniel Carter AD](screenshots/Daniel%20Carter%20AD.png)  
![Password Reset](screenshots/Daniel%20Carter%20AD%20password%20reset.png)  
![Daniel Carter Jira Ticket](screenshots/Daniel-Carter-Jira.png)

</details>

---

## Scenario 3: Account disabled (Emma Singh)
**Issue:** User unable to log in (reported as locked out after multiple attempts).  
**Investigation:** Accessed Active Directory, located the user account and checked its status. The account was disabled.  
**Resolution:** Re-enabled the account in Active Directory and confirmed login access.

<details>
<summary><b>View evidence</b></summary>

![Emma Singh AD](screenshots/Emma-Singh-AD..png)  
![Emma Singh Account Enabled](screenshots/Emma%20Singh%20account%20enabled.png)  
![Emma Singh Jira](screenshots/Emma%20ticket%20done.png)

</details>

---

## Scenario 4: Azure VMs cannot ping each other
**Issue:** Two Azure virtual machines on separate virtual networks could not reach each other. Ping failed with "Destination host unreachable".  
**Investigation:** Setting up VNet peering in the Azure portal showed an error: both networks used the same IP range (10.0.0.0/16), which stops them from connecting.  
**Resolution:** Deleted VM-2 and its OS disk, then rebuilt it on vm-1-vnet so both machines shared one network. Then enabled the File and Printer Sharing (Echo Request - ICMPv4-In) rule in Windows Firewall instead of turning the firewall off.  
**Result:** A final ping test returned replies with 0% packet loss, confirming that ICMP echo requests are no longer blocked by the Windows Firewall. The screenshot shows the test run from the VM-1 session.  
**What I learned:** Plan IP ranges early so networks do not overlap. Cloud traffic has to pass two layers, the Azure network and the Windows Firewall, and both must be configured correctly.

<details>
<summary><b>View evidence</b></summary>

**1. The problem:** ping failed with Destination host unreachable.  
![Ping failure](screenshots/Ping-destination-host-unreachable.png)

**2. The cause:** both networks used the same IP range.  
![VNet peering overlap error](screenshots/vnet_peering_overlap_error.png)

**3. The rebuild:** VM-2 deleted, then recreated on vm-1-vnet.  
![Delete VM-2](screenshots/Delete-vm2.png)  
![Create new VM-2](screenshots/Create-new-vm2.png)

**4. The firewall fix:** the ICMPv4 echo request rule enabled.  
![Windows Firewall rule](screenshots/vm2-re-enable%20ICMP.png)

**5. The proof:** ping replies with 0% packet loss.  
![Successful ping](screenshots/vm1-ping-local-ip-success.png)

</details>

---

## Scenario 5: Printer offline (Sarah Patel)
**Issue:** User reported her office printer was showing as offline and she could not print urgent documents for an upcoming meeting.  
**Investigation:** Checked the computer settings, found it was missing the right software drivers, and downloaded them from the manufacturer website.  
**Resolution:** Installed the correct printer software, entered the security PIN to connect it, ran a test print to confirm it worked, and closed the ticket in Jira.  
**What I learned:** Modern network printers use a physical security PIN to prove you are next to the machine. Fixing a printer often takes two parts: a temporary tool (HP Easy Start) to find and unlock the printer, and a permanent app (HP Smart) for day-to-day use.

<details>
<summary><b>View step-by-step evidence</b></summary>

**1. Finding the printer software:** went to the official HP support website for the HP DeskJet 2800e All-in-One series.  
![Step 1](screenshots/Image-1.png)

**2. Checking the operating system:** confirmed the computer was running Windows 11 so the correct software was downloaded.  
![Step 2](screenshots/Image-2.png)

**3. Starting the setup app:** opened the downloaded HP Easy Start installer.  
![Step 3](screenshots/Image-3.png)

**4. Finding the printer over Wi-Fi:** the setup app scanned the network and found the printer.  
![Step 4](screenshots/Image-4.png)

**5. Entering the security PIN:** retrieved the PIN from the label inside the ink cartridge door and typed it into the app.  
![Step 5](screenshots/Image-5.png)

**6. Choosing the recommended driver:** selected the HP Smart package so the computer got the drivers it needed.  
![Step 6](screenshots/Image-6.png)

**7. Verification and test print:** the HP Smart dashboard showed a green checkmark and a test print succeeded.  
![Step 7](screenshots/Image-7.png)

**8. Closing the ticket:** left a final note for the user in Jira Service Management and set the ticket to Resolved.  
![Step 8](screenshots/Image-8.png)

</details>

---

## Scenario 6: Entra ID password reset (Daniel Carter)
**Issue:** User unable to sign in after forgetting his password (simulated).  
**Investigation:** Opened the Microsoft Entra admin center, located the user account and confirmed it was enabled and a member of the Helpdesk-Lab-Users group.  
**Resolution:** Reset the password as an admin. A temporary password was generated and the user must change it at next sign-in. The audit log confirms the reset completed successfully.  
**Security note:** The temporary password was not written in the ticket or shown in the screenshots. Security Defaults was already enabled for the tenant (checked, not configured), which requires MFA registration.  
**Scope:** The test users and group were created in a free Entra ID tenant. The test user did not sign in, so the first sign-in password change was not tested.

<details>
<summary><b>View evidence</b></summary>

![Entra users](screenshots/entra-users.png)  
![Helpdesk-Lab-Users group](screenshots/entra-group-members.png)  
![Reset password panel](screenshots/entra-reset-password.png)  
![Audit log showing the reset](screenshots/entra-audit-log.png)  
![Security defaults enabled](screenshots/entra-security-defaults.png)

</details>

