# Gone Phising — TryHackMe

**Platform:** TryHackMe (Advent of Cyber 2026, Day 3) · **Type:** guided, browser-based (no attack box) · **Date:** 2026-12-03

## Summary
Day 3 of Advent of Cyber 2026 is a phishing-awareness room. The story: McSkidy runs the security operations centre for TBFC, whose headquarters sit on `wareville.thm`. She wakes on 1 December to find Wareville empty. The day before, every resident got a personalised email from "their employer" offering a fully paid December off. They believed it, packed a bag and left. Nobody broke in and no password was cracked. It was just a message that people trusted.

The room explains why phishing works, turns that into a five-point red-flag checklist, then puts you in McSkidy's chair to sort a live inbox of 11 emails into Phishing or Legitimate. Clear the pass threshold and the inbox shows the flag. There's no exploitation and there are no terminal commands. The whole skill is reading a message properly.

## What each task covered

**Task 1: The Story.** Sets up the deserted town and the one email that emptied it. The "You've won a prize!" button opens a fake TryHackMe "Daily Prize Draw" notification for an iPhone 17 Pro Max (retail value $1,999). It has a "Claim expires in" countdown and a big red "Claim my iPhone 17 Pro Max" button. Clicking claim reveals it as a phishing attempt. Mark as spam instead points you to where a real THM prize would show up, your own dashboard, which you can open yourself without trusting the notification. The reveal names the three things that made it convincing: **the branding** (THM logo, colours and layout), **the urgency** (a countdown so you act before you think) and **the prize** (specific, desirable and addressed to you).

**Task 2: Why Phishing Works.** It opens with the 2013–2015 fraud where Google and Facebook wired more than $120 million to a man in Lithuania. He registered a company in Latvia under the same name as Quanta Computer, a real supplier both firms already paid, then emailed forged invoices to the staff who paid that supplier's bills. Phishing is persuasion, not hacking. It's a form of **social engineering** that targets people, not machines. The Wareville email pulled three levers at once: **authority** (it came "from your employer"), **a tempting offer** (December off, fully paid) and **urgency** (act before the offer disappears). AI has removed the old giveaway of mass scams, which was that every email looked the same. Now one campaign can produce thousands of unique, personalised variants. The lifecycle is: pick a target, craft the lure, send it at scale (from a lookalike address), exploit the click, then cash out. Spam filters catch a lot but not everything, so the reader is the last line of defence.

**Task 3: Reading the Red Flags.** The case study is the March 2016 attack on a US presidential campaign. A staffer got a fake Google security alert and forwarded it to the help desk, which replied "legitimate". The aide who wrote that reply later said he'd meant to type *illegitimate*. The button was clicked, a password went into a lookalike login page, and the private Gmail messages were published. The tell was that the button pointed at a `bit.ly` shortened link, and no genuine Google security alert sends you to a link shortener. The task turns the levers into five red flags (below), shows how to preview a link without clicking it, and teaches you to confirm unexpected requests through a **second channel**. It also makes the point that good grammar is no longer proof an email is safe.

**Task 4: Sit in McSkidy's Chair.** This is the Wareville inbox: 11 emails, one at a time. For each one you expand the sender and read the real address, hover the link, weigh the greeting, urgency and offer, then click **Phishing** or **Legitimate**. After each answer the inbox shows the red flags and explains the verdict. The twist is **"Not Everything Is a Trap"**. A genuine email can still have a scary subject line and demand quick action. A polished email with perfect grammar can still be fake. Some phishing comes from a real, correct address because the sender's own mailbox was stolen first. So you judge the sender and the destination, not the mood. Email 1 of 11 is from "Diane Okafor, CFO", subject *"Quick Favor, Need This Handled Today"*. It asks you to pick up a few gift cards for a client gesture ("I'll pay you back as soon as I'm free") and ends with "Please handle it today and let's keep this between us for now."

## Answers
- Task 1, read the scenario: *No answer needed*
- Task 2, what category of attack tricks a person into acting rather than breaking into software: `social engineering`
- Task 2, which persuasion lever time pressure creates: `urgency`
- Task 2, phishing targets ______ rather than machines: `people`
- Task 3, desktop action to preview a link's true destination: `hover`
- Task 3, TBFC HR display name with a capital `I` in place of a lowercase `l` in the domain: `lookalike domain`
- Task 3, confirming an urgent request through a separate, known-good route: `second channel`
- Task 4, the flag the Wareville inbox reveals: `THM{REDACTED}`
- Task 4, further phishing rooms: *No answer needed*

## Key concepts shown

The five red flags:
```
1. Real sender vs display name   - the display name is just a label ("TBFC HR"); expand it and read the real address
2. Lookalike domains             - built to survive a quick glance and fail a careful one
3. Masked links                  - "Confirm my holiday" can point anywhere
4. Urgency and pressure          - "Act today or lose your paid December off"
5. Generic greetings             - "Dear Customer" = the same message sent to thousands
```

The lookalike domain examples from the room:
```
wareville.thm      # the real one
wareviIle.thm      # lowercase l swapped for a capital I
wareville-hr.thm   # extra word added
warevile.thm       # a letter dropped
```

Checking a link before you click:
```
Desktop: hover over the link, read the true destination in the bottom corner of the browser
Mobile:  long-press the link to preview the address in a popup
Preview domain doesn't match what was promised -> don't click
```

The phishing campaign lifecycle (Task 2 diagram):
```
1. Pick the target   - the whole town at once
2. Build the bait    - fake council email, free holiday
3. Send it           - from a lookalike address
4. The hook          - everyone clicks the link
5. The payoff        - town emptied, logins stolen
```
Clicking a link doesn't hand over your login by itself. The danger is the page it opens, which talks you into typing your credentials so they can be harvested.

Second channel:
```
Unsure about a request? Contact the person a different way (call them, walk to their desk) and ask "did you send this?"
Never use the phone number or contact details inside the suspicious message - you may just reach the attacker.
```

The habit to keep:
```
verify the source -> verify the destination -> verify the request
anything fails -> don't click, report it, confirm through a second channel you already trust
Before acting, ask: was I expecting this?
```

## The inbox, email by email (from the walkthrough video)
The room's rules for the inbox: every real TBFC email comes from `wareville.thm`. If the sender address or a link doesn't end there, be suspicious. You get two lives, and a wrong call costs one.

The presenter says plainly that everyone's inbox is different, so these are the calls made in the video, not a fixed answer key:

| Email (as described in the video) | Call | What gave it away |
|---|---|---|
| TBFC Help Desk: your account will be suspended | Phishing | Hovering the action link shows a different, non-Wareville domain |
| Cloud Drive: storage full, upgrade now | Phishing | The link goes to a malicious domain |
| Final reminder: claim your free dash cam | Phishing | Generic "Hello" greeting, and the link isn't a Wareville link |
| Sam Whitfield: can we move our 2pm to 3pm? | Legitimate | No links, and the sender domain is the real one |
| (two more, not named in the video) | Legitimate | Real sender address and a real Wareville link |
| Unusual activity on your TBFC Cloud account | Phishing | Both the sender domain and the link are wrong, even though the pretext is good |
| Diane Okafor, CFO: Quick favour, need this handled today | Phishing | Urgency, gift cards, and "keep this between us" |
| Business development opportunity: reply with your resume | Phishing | It isn't from Wareville |
| TBFC Rewards: you've won a seasonal bundle, claim within 48 hours | Phishing | Prize plus a deadline. If it sounds too good to be true, it is |
| Sender on Wareville with one L missing | Phishing | Lookalike domain (`warevile.thm`) |

Clear the pass threshold and the flag appears on screen. The video also recommends reading the feedback after every call, because that's where you actually learn.

## Further rooms (recommended by the room)
- Phishing Basics
- Phishing Analysis Fundamentals
- Phishing Emails in Action

## Lessons
- Read the real address behind the display name before anything else. The name is whatever the sender typed.
- Hover before you click. A link shortener in a "security alert" is a giveaway on its own, even when the other four checks look fine.
- Use the room's one rule hard: if the sender or the link doesn't end in the real domain, it's phishing, however friendly or official it reads.
- AI lets attackers tailor urgency to what you personally care about, so feeling the pull is normal. Slow down because of it.
- Clean grammar doesn't make an email safe, and a scary email isn't automatically a scam. Judge the sender and the destination, not the tone.
