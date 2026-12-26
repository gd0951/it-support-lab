# Independent ticket challenge

I wanted to show that I can work through helpdesk tickets on my own, without step-by-step instructions. So I set up a Jira project for my [Active Directory home lab](../active-directory-home-lab/README.md) and had Claude, an AI assistant, raise realistic tickets for me to solve.

**The rules**

- I created the test users Claude listed, but I hadn't seen any ticket until I opened it.
- No help for the first 15 minutes. Any hint after that would be shown in the table below. I used none.
- Times are my own estimates.

## Results

| Ticket | Type | Time | Hints used |
|---|---|---|---|
| [KAN-5: New starter, Maya Patel](#kan-5-new-starter-maya-patel-sales) | Service request | About 8 minutes | None |
| [KAN-6: No S: drive on my PC](#kan-6-no-s-drive-on-my-pc) | Incident | About 6 minutes | None |

## KAN-5: New starter, Maya Patel (Sales)

**The request.** HR asked for a company account for a new Sales starter, with the same access as the rest of the team, ready for her first day.

**What I did**

1. Asked HR for her job title and any extra access, and carried on with the standard Sales setup in the meantime.
2. Created her account in the **Staff** OU, so the drive-mapping policy applies to her.
3. Added her to the **Sales** group.
4. Gave her a temporary password, kept out of the ticket.

**How I checked.** I signed in as Maya on the Windows 11 PC. The **S:** (Sales) drive appeared and there was no **H:** (HR) drive, so she has Sales access and nothing more.

**The reply.** I told HR the account was ready and what she can access. I also said I had assumed Sales-only access, because no extra requirements came back.

<details>
<summary>View evidence (7 screenshots)</summary>

<br>

**1. The ticket as I received it**

<img src="../screenshots/kan5-1-ticket.png" width="480" alt="KAN-5 ticket as received">

**2. My first reply to HR**

<img src="../screenshots/kan5-2-first-reply.png" width="480" alt="First reply on KAN-5">

**3. Creating the user inside the Staff OU**

<img src="../screenshots/kan5-3-create-user-in-staff-ou.png" width="600" alt="Creating a new user in the Staff OU">

**4. Maya is a member of Sales**

<img src="../screenshots/kan5-4-member-of-sales.png" width="600" alt="Maya Patel Member Of tab showing Sales">

**5. Signing in as Maya**

<img src="../screenshots/kan5-5-signed-in-as-maya.png" width="400" alt="Windows 11 sign-in as Maya Patel">

**6. Only the S: drive is mapped**

<img src="../screenshots/kan5-6-s-drive-mapped.png" width="600" alt="File Explorer showing only the S: drive">

**7. My closing reply**

<img src="../screenshots/kan5-7-closing-reply.png" width="480" alt="Closing reply on KAN-5">

</details>

## KAN-6: No S: drive on my PC

**The problem.** Jordan, who joined Sales last week, could open the Sales files by typing `\\DC01\Sales`, but did not have an **S:** drive like the rest of the team.

**What I checked.** I opened the **Sales** group. Jordan was a member, so his access was right. But his account was in the default **Users** folder, while everyone else in Sales is in the **Staff** OU.

**The cause.** The drive-mapping policy is linked to the Staff OU only, so it never applied to Jordan.

**The fix.** I moved Jordan's account into the **Staff** OU.

**How I checked it worked.** I signed in as Jordan again and the **S:** drive appeared.

**The reply.** I explained the cause in plain English, asked Jordan to sign out and back in, and told him to get in touch if the drive still didn't show.

<details>
<summary>View evidence (6 screenshots)</summary>

<br>

**1. The ticket as I received it**

<img src="../screenshots/kan6-1-ticket.png" width="480" alt="KAN-6 ticket as received">

**2. Jordan is in Sales, but his account is in the Users folder**

<img src="../screenshots/kan6-2-jordan-in-users-folder.png" width="600" alt="Sales group members, with Jordan Lee in the Users folder">

**3. Moving his account to the Staff OU**

<img src="../screenshots/kan6-3-move-to-staff-ou.png" width="600" alt="Move dialog with the Staff OU selected">

**4. Signing in as Jordan**

<img src="../screenshots/kan6-4-signed-in-as-jordan.png" width="400" alt="Windows 11 sign-in as Jordan Lee">

**5. The S: drive now appears**

<img src="../screenshots/kan6-5-s-drive-mapped.png" width="600" alt="File Explorer showing the S: drive">

**6. My closing reply**

<img src="../screenshots/kan6-6-closing-reply.png" width="480" alt="Closing reply on KAN-6">

</details>

## A note on testing

This is a home lab, so I signed in as the test users myself to prove each fix. In a real workplace I wouldn't sign in as someone else. I'd ask them to sign out and back in and confirm it works. The people in these tickets are made up.
