# TryHackMe Advent of Cyber 2026 — Day 2: Key Under the Mat

This room is about why predictable passwords fail and how to protect accounts when a password is exposed. I worked through the password lessons, then completed the three **PassSec** arcade challenges: **The Break-In**, **The Stalker's Notebook**, and **The Spare Key**.

## 1. What makes a password weak?

McSkidy's investigation starts with the elves using passwords such as `snowflake123`, `santa`, and `wareville1`. Each is easy to guess because it uses a common word, a theme related to the user, or a simple number suffix. The lesson also shows other weak choices: `123456`, `password`, names with birth years, and keyboard walks such as `qwerty` or `tyuiop`.

The room describes three ways an attacker might take advantage of these choices:

| Technique | How it works | Weakness it uses |
| --- | --- | --- |
| Brute force | Tries character combinations systematically. | Short, predictable passwords. |
| Dictionary attack | Tries common words, known passwords, and common variations. | Dictionary words and patterns such as `Password1!`. |
| Credential stuffing | Tries leaked username and password pairs on other services. | Reusing a password across accounts. |

**Task 2 answers:** The technique that reuses leaked credentials is **credential stuffing**. A sequence of adjacent keyboard keys is a **keyboard walk pattern**.

## 2. Building a stronger password

The room emphasizes **length** as the most important password practice. Its example grows from the single word `dragon` to a longer phrase, then replaces related words with unrelated ones. The point is that length helps most when the result is also difficult to predict. Adding familiar substitutions such as `a` → `@` or a year at the end offers little protection on its own; password guessing tools try those variations.

For an account you actually use, generate a long, unique password with a password manager. If you need to remember a passphrase, choose several *randomly selected* unrelated words. The example phrases in the room and in this writeup are public, so they should never be used as real passwords.

**Task 3 answer:** **Length**.

## 3. Password managers and MFA

Reusing a password means one website's breach can expose accounts elsewhere. A password manager solves the memory problem by generating and storing a different password for each account. The one password you must remember to unlock its vault is the **master password**.

Multi-factor authentication (MFA) adds another check, such as an authenticator app or security key. In the room's example, a stolen password alone is insufficient to sign in to an account protected by a second step.

**Task 4 answer:** **Master password**.

## 4. Save Wareville Passwords: PassSec arcade

### The Break-In

This challenge shows the order in which a password guessing checklist tries easy candidates: famous passwords, dictionary words, words with a number or year, common letter substitutions, and finally every character combination. The exercise catches `Sunset2019` at the word-plus-year step. It also catches `P@ssw0rd!` because the symbol swaps are well known.

![The Break-In checklist catches a word with an added year](attachments/74a1f040fa6d3bf03b57d17ea25d71d4_MD5.png)

![Common letter substitutions also appear on the checklist](attachments/595b9b98e0e1b682e9f5c0dcc005ee7c_MD5.png)

The contrasting example uses four unrelated random words: `river otter maple cloud`. It illustrates why a long, unpredictable passphrase is harder to guess than a familiar word with cosmetic changes. Completing the challenge reveals the flag.

![Four unrelated words used as the safer example](attachments/faab9a7e29b503c23044968719b1a960_MD5.png)

![The Break-In completion flag](attachments/6c1c789aaa158240752d3e32fbf57449_MD5.png)

### The Stalker's Notebook

The first exercise asks which new password cannot be built from Elf Maya's personal details. The safe choice is the unrelated-word phrase `kettle-harbor-violet-spoon`, rather than a pet name, a team, or a year connected to her life.

![Choosing unrelated words instead of Maya's personal details](attachments/ec959419b30b5ebaa1dd91fc1c47835f_MD5.png)

Next, the challenge gives three public profiles and asks for the passwords that their owners made from information they posted:

| Profile | Public clues | Password shown by the exercise |
| --- | --- | --- |
| Elf Jake T. | His car's nickname **Bessie** and graduation year **2015**. | `Bessie2015` |
| Elf Priya K. | Her cat **Milo** and anniversary year **2019**. | `Milo2019` |
| Elf Tom R. | His name **Tom** and championship year **2011**. | `tom2011` |

![Jake's profile and the password formed from his posts](attachments/c8130e160a0413681c3ad2caec78bb07_MD5.png)

![Priya's profile and the password formed from her posts](attachments/a7d1be7a49bbeb82e652309a3d3fa6e5_MD5.png)

![Tom's profile and the password formed from his posts](attachments/8ce5923fad664d9df46d2c1bc680a4fa_MD5.png)

These examples show why personal information is a poor source for passwords, even when the final result includes numbers. The room awards the second flag after all three profiles are solved.

![The Stalker's Notebook completion flag](attachments/9d33fdcab23f288511237b3e7b66d146_MD5.png)

### The Spare Key

The final challenge focuses on password reuse and the value of a second sign-in step. Its closing screen explains that **CloudDrive** resisted a stolen password because two-step verification was enabled. The practical fix is to use a unique password for each site, keep them in a password manager, and enable MFA for important accounts.

![The Spare Key's closing lesson about unique passwords and two-step verification](attachments/e7cd8e7b52f3a4501ed5fbeb1949b248_MD5.png)

![PassSec arcade showing all three challenges cleared and their flags](attachments/f0efd67da842f51d3e32323977bead9a_MD5.png)

## Answers and flags

| Room question | Answer |
| --- | --- |
| Technique that reuses the same leaked password across services | **Credential stuffing** |
| Pattern used in passwords such as `qwerty` and `tyuiop` | **Keyboard walk pattern** |
| Most important password practice | **Length** |
| Password used to unlock a password manager | **Master password** |
| The Break-In flag | `THM{Ch3ckl1st_B34ts_H4ck3rs}` |
| The Stalker's Notebook flag | `THM{Y0ur_P0st5_4r3_Clu35}` |
| The Spare Key flag | `THM{MFA_St0ps_Br34ch3s}` |

The overall lesson is to use long, unpredictable, **unique** passwords, store them in a password manager, and enable MFA wherever it is offered.

