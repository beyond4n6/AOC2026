# TryHackMe Advent of Cyber 2026 — Day 1: Who's Home?

McSkidy needs to identify the employee of the month, the new intern, and an account that does not belong on her workstation. I used the Mail and Notice Board apps for the first two questions, then correlated Security log events with local administrator group membership for the impostor.

## 1. Employee of the month

I opened **Mail** from the workstation desktop and read the HR announcement. Its subject is **“Employee of the Month: Vihari!”** and the message calls Vihari the **IT Lead**. It also says Vihari would log in remotely over the holidays, which provides useful context when reviewing remote access later.

![Workstation desktop with Mail, Notice Board, Event Viewer, and Local Users and Groups](attachments/3a3362d7b5754e6f81d8a7c8cc30d6aa_MD5.png)

![HR email identifying Vihari as employee of the month and IT Lead](attachments/a1fe9566502394014a830fcaa7a95805_MD5.png)

## 2. New intern and account policy

The **Notice Board** welcomes **Buzz** as the new intern. Another note, signed by Vihari, says the built-in **Administrator** account is for emergencies only and that nobody should be using it. That policy makes activity under the built-in account worth investigating.

![Notice Board naming Buzz and stating the emergency-only Administrator policy](attachments/fe5d63a96282ef6931bcd6c402fd04b4_MD5.png)

## 3. Finding the impostor

I reviewed **Event Viewer → Windows Logs → Security**. Event ID **4720** records a user account creation, while the displayed **4624** events record successful sign-ins. The log shows three account creation events. In the investigation, two were attributed to Vihari, the IT Lead. The third stands out because its **Subject** is the built-in `Administrator` account, contrary to the Notice Board policy. The supplied screenshots show the timestamps of all three 4720 events; only the suspicious event's details are shown.

| Time shown in Event Viewer | Event | Observation                                                                                |
| -------------------------- | ----- | ------------------------------------------------------------------------------------------ |
| 18 Nov 2026, 11:20:14      | 4720  | Account creation attributed to Vihari during the review.                                   |
| 29 Nov 2026, 23:41:09      | 4624  | `Administrator` signed in with logon type **10 (Remote)**, consistent with an RDP session. |
| 29 Nov 2026, 23:47:36      | 4720  | `Administrator` created **`betti_user`**.                                                  |
| 29 Nov 2026, 23:52:10      | 4624  | **`betti_user`** signed in with logon type **10 (Remote)**.                                |
| 30 Nov 2026, 10:05:22      | 4720  | Account creation attributed to Vihari during the review.                                   |

The Administrator sign-in came **6 minutes 27 seconds** before `betti_user` was created. The new account signed in remotely **4 minutes 34 seconds** after its creation. This sequence links the emergency account's use to the new account, although the screenshots alone do not identify the person operating the Administrator session.

![Event 4624 showing a remote Administrator logon](attachments/b006769dffa3e413f09e36e7480283ed_MD5.png)

![Event 4720 showing Administrator creating betti_user](attachments/e971ecd383de1d067b0dc19c7d125cbc_MD5.png)

![Event 4624 showing a remote betti_user logon](attachments/d3eb516a8c7dab8999c1c6adfdfbf2ad_MD5.png)

I then checked **Local Users and Groups → Groups → Administrators**. `betti_user` is a member, so the account has full local administrator access. Combined with the creation and remote sign-in events, this identifies it as the impostor account to contain.

![Administrators group membership including betti_user](attachments/c29e9331d350f35a174b0008064f77cf_MD5.png)

## Containment and recommendations

In the room, I opened **Local Users and Groups → Users → `betti_user`** and selected **Account is disabled**. The confirmation screen shows the account was disabled.

![betti_user properties with Account is disabled selected](attachments/00770b370adaf0ce93a6f9962c033846_MD5.png)

![Confirmation that betti_user was disabled](attachments/a74ffc482de97c5b351a04b6a712799a_MD5.png)

Additionally, need to check whether it belongs to any other privileged groups, and review any sessions or tasks it started. Investigate the Administrator sign-in: determine the RDP source address and whether the built-in account's credentials were exposed. Reset or rotate those credentials if compromise is confirmed or suspected. Inspect later logons, account and group changes, scheduled tasks, services, and file access for anything created or modified during the session.

Restrict RDP to approved users and trusted paths, use multifactor authentication where available, keep the emergency account under controlled access, and alert on its use, new local accounts, and new Administrators group members.

## Answers

| Question              | Answer                        | Evidence                                                                                                                                |
| --------------------- | ----------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Employee of the month | **Vihari**                    | The HR email names Vihari and identifies her as the IT Lead.                                                                            |
| New intern            | **Buzz**                      | The Notice Board welcomes Buzz during his first week.                                                                                   |
| Impostor account      | **`betti_user`**              | The built-in Administrator created it after a remote sign-in; it then signed in remotely and appears in the local Administrators group. |
| Flag                  | `THM{b3tt1_d4ngs_l0ck3d_0ut}` |                                                                                                                                         |

