# Gurtaj Deol - IT Support Lab

Simulated IT support environment using **Active Directory**, **Jira Ticketing**, **Azure Cloud Networking**, and **Device Troubleshooting**.

This lab demonstrates how I receive, troubleshoot, and resolve real-world user tickets from start to finish.

**Looking for:** 1st line IT support / service desk roles in London.

## Summary of scenarios

| # | Scenario | Tools | Outcome |
|---|----------|-------|---------|
| 1 | Account disabled (Sarah Jenkins) | Active Directory, Jira | Account re-enabled and login confirmed |
| 2 | Password reset (Daniel Carter) | Active Directory, Jira | Password reset, user must change it at next logon |
| 3 | Account disabled (Emma Singh) | Active Directory, Jira | Account re-enabled and login confirmed |
| 4 | Azure VMs could not ping each other | Azure VNets, Windows Firewall | Overlapping IP ranges fixed, ICMP firewall rule enabled |
| 5 | Printer offline (Sarah Patel) | HP Easy Start, HP Smart, Jira | Drivers installed, test print passed, ticket resolved |
| 6 | Password reset (Daniel Carter, cloud) | Microsoft Entra ID | Test users and group created, admin password reset confirmed in audit log |

## Skills demonstrated

- Microsoft Entra ID (cloud) user administration: creating users and groups, admin password resets and checking audit logs
- Active Directory user administration: enabling accounts and resetting passwords
- Service desk ticket handling in Jira Service Management: customer replies, internal notes and resolving tickets
- Basic Azure networking: virtual networks, IP address ranges, the VNet peering overlap error and VM deployment
- Windows Firewall: enabling a specific ICMP rule instead of turning the firewall off
- Windows 11 device troubleshooting: printer drivers and setup using the manufacturer tools
- Clear written documentation with screenshot evidence for every scenario

---
---

## Scenario 1 – Sarah Jenkins (Account Disabled)
**Issue:** User unable to log in due to account being disabled.  
**Resolution:** Re-enabled the user account and verified login access.  
**Note:** The Active Directory display name in the evidence screenshot appears as "Sarah SJ. Jacobs". It is the same account as Sarah Jenkins in the ticket.

**Evidence:**  
![Sarah Jenkins AD Enabled](screenshots/Sarah%20Jenkins%20AD%20account%20enabled.png)  
![Sarah Jenkins Jira](screenshots/Sarah%20Jenkins%20Jira%20Image%20.png)

---

## Scenario 2 – Daniel Carter (Password Reset)
**Issue:** User unable to log in due to password issues.  
**Investigation:** Accessed Active Directory, located the user account.  
**Resolution:** Performed password reset and confirmed access.  
**Security note:** Identity verified (simulated) before the reset. The temporary password was shared through a secure channel, not written in the ticket, and the user must change it at next logon.

**Evidence:**  
![Daniel Carter AD](screenshots/Daniel%20Carter%20AD.png)  
![Password Reset](screenshots/Daniel%20Carter%20AD%20password%20reset.png)  
![Daniel Carter Jira Ticket](screenshots/Daniel-Carter-Jira.png)

---

## Scenario 3 – Emma Singh (Account Disabled)
**Issue:** User unable to log in (reported as locked out after multiple attempts).  
**Investigation:** Accessed Active Directory, located the user account and checked its status. The account was disabled.  
**Resolution:** Re-enabled the account in Active Directory and confirmed login access.

**Evidence:**  
![Emma Singh AD](screenshots/Emma-Singh-AD..png)  
![Emma Singh Account Enabled](screenshots/Emma%20Singh%20account%20enabled.png)  
![Emma Singh Jira](screenshots/Emma%20ticket%20done.png)

---

## Scenario 4: Azure Cross-VNet Routing Failure & Security Hardening

### 📌 Objective
Fix a network connection problem between two Azure Virtual Machines by resolving an IP address conflict, fixing the Virtual Network setup, and changing Windows Firewall rules to allow ping tests safely.

---

### 🛠️ Step-by-Step Walkthrough

#### 1. Finding the Problem
At first, two separate networks were created in the same resource group: `vm-1-vnet` and `vm-2-vnet`. When trying to log into VM-1 and ping the other machine, the connection failed completely with a "Destination host unreachable" error.

![01_initial_ping_failure](screenshots/Ping-destination-host-unreachable.png)

When looking at the Azure portal to connect the two networks using **VNet Peering**, a red error message appeared. It showed that both networks were using the exact same IP range (`10.0.0.0/16`), which prevents them from talking to each other:

![02_vnet_peering_overlap_error](screenshots/vnet_peering_overlap_error.png)

#### 2. Deleting and Rebuilding the Setup
To fix this overlapping network problem, the broken setup had to be removed. `VM-2` was completely deleted along with its OS disk to clear the way for a clean install.

![03_delete_misconfigured_vm](screenshots/Delete-vm2.png)

A new virtual machine was then created. During the **Networking** step of the setup wizard, the new machine was put directly onto `vm-1-vnet` so that both machines shared a working network path.

![04_correct_vnet_provisioning](screenshots/Create-new-vm2.png)

#### 3. Fixing the Windows Firewall
With both servers finally on the same network layout, the connection paths were open. Instead of unsafely turning off the entire firewall, the target server’s **Windows Defender Firewall** settings were opened using Remote Desktop (RDP). 

The rule for **File and Printer Sharing (Echo Request - ICMPv4-In)** was turned on. The green checkmark confirms that ping requests are now safely allowed through.

![05_windows_firewall_rule_adjustment](screenshots/vm2-re-enable%20ICMP.png)

#### 4. Final Testing and Proof
A final ping test was run after the Windows Firewall rule was enabled. It returned replies with 0% packet loss, confirming that ICMP echo requests are no longer blocked by the Windows Firewall. The screenshot shows the test run from the VM-1 session.

![06_successful_ping_reply](screenshots/vm1-ping-local-ip-success.png)

---

### 🧠 Key Learnings
* **Plan IP Ranges Early:** Always make sure different networks use different IP ranges before deploying them so you don't have to delete and restart.
* **Two-Layer Security:** Network traffic in the cloud has to pass two tests: the outer cloud network layer (Azure VNets and Peering) and the inner operating system layer (Windows Firewall). Both must be configured correctly for things to work.



---

## Scenario 5 – Sarah Patel (Printer Offline & Fix)
**Issue:** User reported her office printer was showing as offline and she could not print urgent documents for an upcoming meeting.  
**Investigation:** Checked the computer settings, found it was missing the right software drivers, and went to the manufacturer website to download them.  
**Resolution:** Installed the correct printer software, entered the security PIN to connect it, ran a test print to confirm it worked, and closed the ticket in Jira.

### 🛠️ Step-by-Step Walkthrough

<details>
<summary><b>1. Finding the Printer Software (Click to expand)</b></summary>
<p>Went to the official HP support website to find the software made exactly for this printer model: the HP DeskJet 2800e All-in-One series.</p>

![01_oem_landing_page](screenshots/Image-1.png)
</details>

<details>
<summary><b>2. Checking the Operating System (Click to expand)</b></summary>
<p>Confirmed that the computer was running Windows 11 so that the correct version of the software would be downloaded.</p>

![02_os_detection](screenshots/Image-2.png)
</details>

<details>
<summary><b>3. Starting the Setup App (Click to expand)</b></summary>
<p>Opened the downloaded "HP Easy Start" installer app on the computer to begin setting up the printer connection.</p>

![03_setup_launch](screenshots/Image-3.png)
</details>

<details>
<summary><b>4. Finding the Printer over Wi-Fi (Click to expand)</b></summary>
<p>The setup app scanned the local wireless network and successfully found the active HP DeskJet 2800 series printer.</p>

![04_device_found](screenshots/Image-4.png)
</details>

<details>
<summary><b>5. Entering the Security PIN (Click to expand)</b></summary>
<p>To safely connect, retrieved the secret security PIN from a label inside the printer's physical ink cartridge door and typed it into the app.</p>

![05_hardware_pin_auth](screenshots/Image-5.png)
</details>

<details>
<summary><b>6. Choosing the Recommended Driver (Click to expand)</b></summary>
<p>Selected the recommended "HP Smart" package option to ensure the computer got all the necessary tools and drivers it needed to print.</p>

![06_driver_framework_selection](screenshots/Image-6.png)
</details>

<details>
<summary><b>7. Verification and Test Print (Click to expand)</b></summary>
<p><b>Activation Phase:</b> Opened the HP Smart app dashboard, which showed a green checkmark confirming the printer is online and active. Ran a test print successfully.</p>

![07_fully_activated_status](screenshots/Image-7.png)
</details>

<details>
<summary><b>8. Closing the Help Desk Ticket (Click to expand)</b></summary>
<p>Went back into Jira Service Management, left a final note for the user explaining that the drivers were reinstalled, and changed the ticket status to Resolved.</p>

![08_jira_ticket_closure](screenshots/Image-8.png)
</details>

---

### 🧠 Key Learnings
* **Physical Security Checks:** Modern network printers use a physical safety PIN to prove you are actually standing next to the machine. This stops random people on the network from connecting to it.
* **App vs. Connection:** Fixing a printer often takes two parts: using a temporary tool (HP Easy Start) to find and unlock the printer on the network, and a permanent app (HP Smart) for day-to-day use.


---

## Scenario 6 – Daniel Carter (Microsoft Entra ID Password Reset)
**Issue:** User unable to sign in after forgetting his password (simulated).  
**Investigation:** Opened the Microsoft Entra admin center, located the user account and confirmed it was enabled and a member of the Helpdesk-Lab-Users group.  
**Resolution:** Reset the password as an admin. A temporary password was generated and the user must change it at next sign-in. The audit log confirms the reset completed successfully.  
**Security note:** The temporary password was not written in the ticket or shown in the screenshots. Security Defaults was already enabled for the tenant (checked, not configured), which requires MFA registration.  
**Scope:** The test users and group were created in a free Entra ID tenant. The test user did not sign in, so the first sign-in password change was not tested.

**Evidence:**  
![Entra users](screenshots/entra-users.png)  
![Helpdesk-Lab-Users group](screenshots/entra-group-members.png)  
![Reset password panel](screenshots/entra-reset-password.png)  
![Audit log showing the reset](screenshots/entra-audit-log.png)  
![Security defaults enabled](screenshots/entra-security-defaults.png)
