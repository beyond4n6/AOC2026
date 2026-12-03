# TryHackMe Advent of Cyber 2026 — Day 3: Gone Phishing

Wareville's residents received an email promising a paid December off. They left town, leaving McSkidy to investigate. This room introduces phishing as **social engineering** and ends with an inbox exercise: decide which messages are genuine by checking the sender, link destination, and request.

## 1. Spotting the lure

The opening “You've won a prize!” message offers an iPhone, starts a countdown, and asks the reader to claim it through a button. An unexpected prize and a deadline are reasons to pause and verify the offer through a trusted source. I treated this message as **phishing**.

![The prize email uses a countdown and a claim button](attachments/b0e1e9a025b668414520e40e56cfaae3_MD5.png)

The room describes three persuasion tactics: **authority** (appearing to speak for an employer), **reward** (a paid holiday), and **urgency** (acting before an offer expires). The goal is to make a person act before checking the request.

## 2. Checks I used

1. Expand the sender details and compare the real email address with the claimed organization. A display name can be chosen freely by the sender.
2. Read the domain carefully for added words, missing letters, or lookalike characters. For example, `wareviIle.thm` uses a capital `I` where `wareville.thm` uses a lowercase `l`.
3. **Hover** over a link on a desktop to preview its destination without opening it. Check whether that destination matches the organization and the visible link text.
4. Treat an unexpected deadline, prize, invoice, or account threat as a prompt to slow down. A calm message can also be malicious.
5. Confirm an unexpected request through a **second channel** you already trust, such as the organization's known website or phone number.

Good spelling, a familiar name, and a believable story do not establish that an email is genuine. Likewise, a security reminder can be genuine even when its subject sounds urgent.

## 3. Wareville inbox verdicts

I opened **View Site** and classified all 11 messages. The exercise's feedback explains each result. The message screenshots and the matching feedback are linked below.

| Message                                                                            | Verdict    | Deciding clue                                                                                                       | Evidence                                                                                                                           |
| ---------------------------------------------------------------------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| TBFC Rewards, “You've Won! Claim Your TBFC Rewards Seasonal Bundle”                | Phishing   | The sender uses an unrelated rewards domain, and the prize has a countdown.                                         | [Message](attachments/a79fb47cd5c873109c88b96f3f3cfea2_MD5.png) · [Feedback](attachments/4a46f9e795e90aa0eaab2b779a821f24_MD5.png) |
| TBFC Human Resources, “2027 Benefits Enrollment Is Now Open”                       | Legitimate | The real sender uses `wareville.thm`, and the link points to the same domain.                                       | [Message](attachments/b2a26437fa6b0bfbf266925f89dba2be_MD5.png) · [Feedback](attachments/1b655b5e81c3685bcebf41df3aecd46c_MD5.png) |
| TBFC Cloud Drive Billing, “We Spotted Unusual Activity on Your TBFC Cloud Account” | Phishing   | The address belongs to a domain outside TBFC, paired with an account warning and a discount.                        | [Message](attachments/f28a8f182a8a96652914efd0d89c320b_MD5.png) · [Feedback](attachments/8f691e519b96f625079fe52a127fb81d_MD5.png) |
| Priya Nadar, “Re: Invoice Follow-Up”                                               | Phishing   | The reply subject pretends to continue a conversation that did not happen; its domain differs from `wareville.thm`. | [Message](attachments/2e391a0106a978f2f99e9816a2f1ec4e_MD5.png) · [Feedback](attachments/09b1bda4ce4ad1b7a52650416dbda9b9_MD5.png) |
| Wareville Parcel Post, “Your Order Has Shipped, Track Your Package”                | Phishing   | The tracking destination uses a lookalike parcel domain and tries to move the reader to a package page.             | [Message](attachments/07600471e1da74d4b8543d6d9c300bfa_MD5.png) · [Feedback](attachments/cd8c02e9163d9454eae0e06ca2c453f7_MD5.png) |
| TBFC IT Security, “Friendly Reminder: Stay Alert for Phishing This Season”         | Legitimate | The real sender is on `wareville.thm`; the email only gives advice and does not ask for a click.                    | [Message](attachments/b5491afc32c60e4212f01828058f2f18_MD5.png) · [Feedback](attachments/2501c5fb728aa85619ff463a641114a8_MD5.png) |
| TBFC Cloud Drive, “Upgrade to 250GB Storage Today”                                 | Phishing   | The real sender has an unrelated domain, while the button hides a destination outside the actual portal.            | [Message](attachments/82507b11bdf1b2f4b2d7ecba12f21e91_MD5.png) · [Feedback](attachments/38d6b3ea92140a9530246cebdf211922_MD5.png) |
| TBFC Helpdesk, “System Maintenance Notice: Your Account Will Be Suspended”         | Phishing   | A lookalike helpdesk domain and a five-hour suspension threat pressure the reader to verify an account.             | [Message](attachments/e1daaab6118f07bae8d3a775efedb584_MD5.png) · [Feedback](attachments/62f8db302fafb7688bac2543d2774a04_MD5.png) |
| TBFC Facilities, “Office Supplies Delivery Confirmation, Received at Front Desk”   | Legitimate | The sender is on `wareville.thm`; the link matches, and the note makes no unexpected request.                       | [Message](attachments/0c3af31fc2837f0330e76e3fd3db0eb0_MD5.png) · [Feedback](attachments/e7fcd48dfa4c822dfb2a1b61a9a155a2_MD5.png) |
| TBFC Rewards & Perks, “A Free World Cup 2026 Fan Bundle Is Waiting for You”        | Phishing   | The sender uses an unrelated fan-bundle domain and urges the reader to claim a prize before it closes.              | [Message](attachments/c9a6e7df6f38ce8fdb19d2ef51442982_MD5.png) · [Feedback](attachments/7d52ebad325300812d4bfde88e918678_MD5.png) |
| Wareville Townhall, “You've Earned It: A Fully Paid December Off!”                 | Phishing   | The sender is not on `wareville.thm`, and the “confirm my holiday” button goes to a different domain.               | [Message](attachments/49394281a4ea3cf6157e40a0ef020441_MD5.png) · [Feedback](attachments/c8f73af5ccc35378dfbca18386e47550_MD5.png) |

The final Townhall email is the lure that emptied Wareville. Its familiar branding and attractive offer do not outweigh the mismatched sender and destination. After classifying every message, the inbox displayed the flag:

![Completed inbox showing the Day 3 flag](attachments/d097c5f82480e3d1784dc174f48ff1f7_MD5.png)

## Answers

| Question | Answer |
| --- | --- |
| Does the opening prize email appear legitimate? | **No** |
| General category of attack | **Social engineering** |
| Persuasion lever created by time pressure | **Urgency** |
| Phishing targets ___ rather than machines | **People** |
| Desktop action to preview a link destination | **Hover** |
| Domain with a substituted lookalike character | **Lookalike domains** |
| Separate, known-good route for confirmation | **Second channel** |
| Wareville inbox flag | `THM{wareville_mcskidy_last_line_of_defense}` |

