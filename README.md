# Gurtaj Deol - IT Support Lab

**1st line IT support / service desk portfolio** | South East London | Looking for 1st line roles in London

A hands-on lab where I work through realistic helpdesk tickets from start to finish: investigate, fix, document and prove it with screenshots. Tools used: **Active Directory, Group Policy, Microsoft Entra ID, Jira Service Management, Azure networking, Windows Firewall and Windows 11 device troubleshooting.**

## At a glance

| # | Ticket | Tools | Result |
|---|--------|-------|--------|
| [1](#scenario-1-account-disabled-sarah-jenkins) | Account disabled (Sarah Jenkins) | Active Directory, Jira | Account re-enabled, login confirmed |
| [2](#scenario-2-password-reset-daniel-carter) | Password reset (Daniel Carter) | Active Directory, Jira | Password reset, must change at next logon |
| [3](#scenario-3-account-disabled-emma-singh) | Account disabled (Emma Singh) | Active Directory, Jira | Account re-enabled, login confirmed |
| [4](#scenario-4-azure-vms-cannot-ping-each-other) | Azure VMs could not ping each other | Azure VNets, Windows Firewall | Overlapping IP ranges fixed, ICMP rule enabled |
| [5](#scenario-5-printer-offline-sarah-patel) | Printer offline (Sarah Patel) | HP Easy Start, HP Smart, Jira | Drivers installed, test print passed, ticket resolved |
| [6](#scenario-6-entra-id-password-reset-daniel-carter) | Cloud password reset (Daniel Carter) | Microsoft Entra ID | Users and group created, admin reset confirmed in audit log |
| [7](#scenario-7-active-directory-home-lab) | Active Directory home lab: build a domain | Windows Server 2022, Active Directory, DNS, Group Policy | Domain built, client joined, share access tested, drive maps applied |

## Skills shown

| Area | What I did |
|------|-----------|
| Active Directory | Enabled disabled accounts and reset passwords (Scenarios 1 to 3) |
| Windows Server | Built a domain controller with DNS, joined a Windows 11 client to the domain, set up shared folders with share and NTFS permissions, and mapped drives with Group Policy (Scenario 7) |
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

---

## Scenario 7: Active Directory home lab
**Goal:** Build a small Windows domain from scratch to practise the access problems a helpdesk sees every day, such as "I can't open this shared folder".  
**Build:** In VirtualBox, set up a Windows Server 2022 domain controller (`lab.local`) with Active Directory and DNS and joined a Windows 11 client to the domain. Created an OU, three users and two groups (Sales and HR), shared folders with share and NTFS permissions, and a Group Policy that maps a drive for each group.  
**Testing:** Signed in as a Sales user and an HR user. Each could open their own share and was refused on the other, and Group Policy gave Sales users an `S:` drive and HR users an `H:` drive.  
**Problem found:** The HR user could not open the HR share because he was no longer in the HR group. I added him again, then signed out and back in so the new membership took effect.  
**What I learned:** Group membership is read at sign-in, so a user has to sign out and in again after being added to a group. Share and NTFS permissions both apply, and the stricter one wins.  
**Scope:** Evaluation copies of Windows in a private lab network. DHCP is not part of this lab, and the second Sales user was not tested separately.  
**Full write-up:** [Active Directory home lab](active-directory-home-lab/README.md) (setup steps, 41 screenshots and a problems table)

<details>
<summary><b>View evidence</b></summary>

![Sam opens the Sales share](active-directory-home-lab/32-sam-opens-sales-share.png)  
![Sam denied access to HR](active-directory-home-lab/34-sam-denied-hr-share.png)  
![Alex denied access to Sales](active-directory-home-lab/36-alex-denied-sales-share.png)  
![Drive maps in the Group Policy](active-directory-home-lab/38-gpo-drive-maps-sales-and-hr.png)  
![Alex has the H: drive](active-directory-home-lab/40-alex-gets-h-drive.png)  
![Sam has the S: drive](active-directory-home-lab/41-sam-gets-s-drive.png)

</details>

---

## Next in the lab
**DHCP on the domain controller**, with tickets such as "PC cannot get an IP address" and "cannot resolve a hostname". CompTIA A+ study is also in progress.
