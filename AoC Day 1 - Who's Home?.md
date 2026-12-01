# Advent of Cyber 2026 — Day 1: Who's Home? — TryHackMe

**Platform:** TryHackMe (Advent of Cyber 2026) · **Difficulty:** Easy / guided · **Date:** 2026-12-01

> Guided, browser-based blue-team room. No AttackBox, no VM, no RDP/VNC/SSH, no shell — the whole thing is point-and-click inside a simulated Windows workstation (ElfOS). There are no exploit commands; the skills are reading **user accounts**, **groups** and the **Windows Security event log**.

## Summary
Wareville has emptied for the holidays, but from her SOC, McSkidy can see someone is still active on the Wareville Workstation. The job is a classic account-triage: list the local accounts, see who's an administrator, use the Security event log to find which accounts were recently **created** and which **logged in** overnight, check each one's alibi (Notice Board + Mail), and **disable** the single account that has admin rights and no reason to be there. Disabling the right account reveals the flag.

## What each task covered

**Operating Systems (intro task).** What an operating system is: the software that sits between you and the hardware and tells the hardware what to do, manages your files/apps and keeps a list of user accounts. ElfOS (McSkidy's OS) behaves like Windows and uses the same Event IDs, so Windows examples apply.

**Task 5 — Keys to the Workshop.** User accounts as a computer "ID badge" (username + password). The difference between **standard users** (Users group) and **administrators** (Administrators group — the master key; can create, change and disable other accounts). Built-in **Administrator** and **Guest** accounts exist on every machine and are normally unused, so a busy one is worth a look. Two admin tools:
- **Local Users and Groups** — lists every account and, via an account's **Member Of** tab, which groups it's in (i.e. whether it's an admin). The **General** tab has the **Account is disabled** checkbox (disable without deleting).
- **Event Viewer** — the machine's diary (Security log), each entry with an Event ID. The two that matter here:
  - `4720` — a user account was created
  - `4624` — an account successfully logged in

**Task 6 — The Uninvited Guest.** The hands-on hunt. Static site (click **View Site → Power On**; McSkidy logs into her admin account on the Wareville Workstation). Find the account that shouldn't be there by following six steps:
1. **Who has access?** `Local Users and Groups → Users` lists every account.
2. **Who are the admins?** `Groups → Administrators` shows the members holding the master key.
3. **Who's new?** `Event Viewer → Security → Filter Current Log… → 4720` — note every newly-created account name.
4. **Who was active last night?** Re-filter on `4624`. The town emptied **18:00 on 30 Nov** and McSkidy logged back in **08:00 on 1 Dec**, so any logon between those times happened overnight. (Lab dates are day/month, so `01/12/2026` is 1 December.)
5. **Check the alibis.** Open the **Notice Board** and **Mail**. Every suspect from steps 3–4 with a good reason to be there is innocent; the one with **no explanation** is the guest.
6. **Lock them out.** Back in Local Users and Groups, open the suspicious account → **General → tick Account is disabled → Apply**. Right account = the flag; wrong account = a warning and it flips back on.

## The triage, worked through
The imposter is an admin-group account created late at night by the built-in Administrator and logging in remotely during the empty-town window, with nothing on the Notice Board or in Mail to explain it. The two decoy overnight logins both have alibis: the backup service account's login matches the "backups run nightly at 2am" notice, and Vihari's remote login is explained by the HR mail naming him **Employee of the Month** and saying he'd work remotely over the holidays. **Buzz** is the genuine new intern (welcomed on the Notice Board), and Holly is on out-of-office leave. That leaves one account — **Betti Dangs (`betti_user`)** — with admin rights, a fresh `4720` creation and an overnight remote `4624` login, and no alibi. Disabling it completes the room. (The flag itself spells out the result: *betti dangs locked out*.)

## Key commands / tools / concepts shown
No shell commands — the artefacts that matter are the Windows tools and the Event IDs:

```
Local Users and Groups  -> every account; Member Of = group membership; General = "Account is disabled"
Groups > Administrators  -> who holds the master key (admin)
Event Viewer > Security > Filter Current Log...
    Event ID 4720  = a user account was created
    Event ID 4624  = an account successfully logged in
    Logon Type 2   = interactive (local, at the keyboard)   e.g. McSkidy's own login
    Logon Type 10  = remote interactive (RDP) — the type to watch for on an overnight login
```

## Answers
- Intro — "What tells hardware what to do?": `operating system`
- Task 5 — group that gives full control of a Windows machine: `Administrators`
- Task 5 — tool that shows a record of events: `Event Viewer`
- Task 5 — Event ID for a successful login: `4624`
- Task 6 — Employee of the Month: `Vihari`
- Task 6 — the new intern: `Buzz`
- Task 6 — flag after disabling the imposter's account: `THM{REDACTED}`

## Lessons
- **4720 (created) + 4624 (logon)** are the two Security Event IDs to pivot on for account triage; filter the log on each in turn rather than scrolling.
- An account in the **Administrators** group that nobody can account for is the first red flag — admin + no alibi = prime suspect.
- Watch **Logon Type**: `2` is someone at the keyboard, `10` is a remote (RDP) session. An overnight remote login to an empty building is exactly what you're hunting.
- Don't accuse the built-in **Administrator** itself — it's a legitimate built-in account. The imposter is the account it *created*.
- Alibi before you disable: a suspicious-looking login (a 2am service account, a remote login) can be fully legitimate once the Notice Board / Mail explains it.
