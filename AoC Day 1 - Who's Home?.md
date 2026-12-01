# AoC Day 1 — Who's Home? — TryHackMe

**Platform:** TryHackMe (Advent of Cyber 2026) · **Difficulty:** Easy · **Date:** 2026-12-01

> **Room type:** This is a **browser-based blue-team lab**, not a boot-to-root box. There is no AttackBox, no VPN, no target IP and no shell — you click **View Site → Power On** and investigate a simulated Windows desktop (ElfOS) in the browser. So there are **no scan/exploit commands and no payloads** in this write-up by design — the work is a Windows account + Event Log investigation done entirely through the GUI. The "Enumeration / Foothold / Privilege escalation / Payloads" headings below are kept for consistency with the repo format and marked accordingly.

## Summary
The town of Wareville has emptied for the holidays, but an account is logging in at 3am. The task is a classic blue-team triage: review the local accounts and the Windows Security event log, work out which users are legitimate (alibied by the Notice Board and Mail), identify the one freshly-created admin account logging in remotely overnight with no explanation, and **disable it** to complete the room and reveal the flag.

## Enumeration (GUI investigation — no shell)
1. **View Site → Power On.** McSkidy auto-logs into her admin account. Desktop apps: *Local Users and Groups*, *Event Viewer*, *Mail*, *Notice Board*.
2. **Local Users and Groups → Users** lists 8 accounts: `Administrator`, `betti_user` (full name "Betti Dangs"), `buzz`, `Guest`, `holly`, `McSkidy_Admin`, `svc_backup`, `vihari`.
3. **Groups → Administrators** holds four members: `Administrator`, `McSkidy_Admin`, `vihari`, **`betti_user`**. An unknown account sitting in Administrators is the first red flag.
4. **Event Viewer → Security log → Filter Current Log → `4720`** (account created): the 29 Nov 23:47:36 entry shows the built-in `Administrator` creating **`betti_user`** late at night. The other creations (vihari→buzz, vihari→holly) are old/normal.
5. **Filter Current Log → `4624`** (successful logon): three logons fall inside the "empty town" window (town emptied 18:00 30 Nov, McSkidy back 08:00 1 Dec) — `vihari` 22:15, `svc_backup` 02:00, `betti_user` 03:12. The `betti_user` logon is a **remote session, Logon Type 10**.
6. **Clear the other suspects before acting:**
   - **Notice Board:** "Welcome to our new intern, Buzz" → `buzz` is legit. "Backups run every night at 2am" → explains `svc_backup`'s 02:00 logon.
   - **Mail:** HR names **Vihari** Employee of the Month and says he'll log in remotely over the holidays → alibis his 22:15 remote logon. Holly is out-of-office until 2 Jan → she's away.
   - That accounts for everyone overnight **except `betti_user`**: remote 3am logon, admin rights, freshly created by the emergency `Administrator` account, with no note or email explaining it.

## Foothold
N/A — no remote access or code execution. This is a defensive GUI lab; "the foothold" is simply identifying the rogue account from the logs above.

## Privilege escalation
N/A — no shell, no privesc. The action is a defensive one: **disable the rogue account.**
- *Local Users and Groups → double-click `betti_user` → General tab → tick **Account is disabled** → Apply.*
- Correct account → the room marks complete and reveals the flag. Wrong account → the room warns you and re-enables it.

## Payloads & code
None. No commands, scripts or payloads were used or possible — the entire room is point-and-click in a simulated Windows GUI. The only technical artifacts that matter are the Event IDs and logon type used to filter the log:
```
Event ID 4720  = a user account was created
Event ID 4624  = a successful logon
Logon Type 10  = remote interactive (RDP) session
```

## Flags / Answers
- **Task 4 — software that tells hardware what to do, manages accounts and runs programs:** `Operating System`
- **Task 5 — group granting full control of a Windows machine:** `Administrators`
- **Task 5 — tool that records events (logins, account changes, service starts):** `Event Viewer`
- **Task 5 — Event ID for account created:** `4720`
- **Task 5 — Event ID for a successful login:** `4624`
- **Task 6 — Employee of the Month:** `Vihari`
- **Task 6 — the new intern:** `Buzz`
- **Task 6 — Logon Type of the overnight remote login:** `10`
- **Task 6 — the imposter account you disable:** `betti_user`
- **Task 6 — flag (revealed after disabling the right account):** `THM{REDACTED}`

## Lessons
- On a Windows account review, **Administrators group membership first** — a stranger holding admin is the loudest red flag.
- **Event ID 4720 (created) + 4624 (logon) with Logon Type 10 (remote)** is the exact trio that fingers a rogue remote admin account.
- Don't disable on suspicion alone — **alibi the normal accounts** (backup service, a documented remote worker, an on-leave user) via the Notice Board / Mail before acting, so you disable the one account nothing can explain.

## Red herrings (do not chase)
- `vihari`'s 22:15 remote logon and `svc_backup`'s 02:00 logon both look suspicious but are fully alibied (Employee-of-the-Month remote-work email; nightly 2am backup notice).
- `buzz` (legit new intern) and `holly` (on out-of-office leave) are not the imposter.
- The built-in `Administrator` account did the creating, but it's a real built-in account — the imposter is the account it *created* (`betti_user`), not `Administrator` itself.
