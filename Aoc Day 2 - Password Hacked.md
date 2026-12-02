# AoC Day 2 - Password Hacked — TryHackMe

**Platform:** TryHackMe (Advent of Cyber 2026) · **Type:** Guided room, static site (no AttackBox, no VM) · **Date:** 2026-12-02

## Summary
McSkidy's SOC flags *unauthorised access confirmed* on SleighTrack, Wareville's gift-tracking system. Someone walked into several elf accounts and changed shipment routes for three regions. The thing they all had in common: terrible passwords (`snowflake123`, `santa`, `wareville1`). The room covers what makes a password weak, how attackers exploit that, how to build a strong one, and why password managers and MFA matter. It ends with **PassSec**, Elf Robin's static-site game with three missions, each giving a flag.

Learning objectives (from the room):
- Understand what makes a password weak or strong.
- Build a strong password using known best practices.
- Understand password managers and multi-factor authentication (MFA).

## What each section covered

**Intro** — The SleighTrack story and the learning objectives. Echo, an AI helper in the bottom-left, gives hints (not answers) if you get stuck. No answer needed.

**Task 2 — What Makes a Password Weak** — A weak password is one an attacker can guess, crack or find with minimal effort. Human nature seeks comfort, so we reuse one password everywhere rather than memorise many. The most common errors: keyboard patterns (`qwerty`, `123456`), personal data (name, DOB, phone), dictionary words, password reuse (one leaked site = every account), and poor storage (saving passwords in the Notes app or a Word doc on the desktop — both seen in real engagements). Then the three attacks: **brute force** (try every combination — cheap to beat only on short passwords), **dictionary attack** (test wordlists instead of every combination — beats longer dictionary-based passwords), and **credential stuffing** (replay leaked username/password pairs elsewhere — the worst, because it exploits reuse).

**Task 3 — Building a Strong Password** — A strong password rests on three ideas: **length**, **complexity**, and **uniqueness** (never reused). The room takes `dragon` and fixes it one step at a time: longer, then unpredictable (random unrelated words), then a sprinkle of complexity (symbols, number/letter swaps). Of the three, length is the starting point and the most important single practice.

**Task 4 — Password managers and MFA** — A password manager is a single vault behind one **master password**; it generates and stores a unique, complex password per account and autofills it in your browser/phone, so you never need the Notes-app habit. MFA adds a second layer so a stolen password alone can't log in. The three factor categories: *something you know* (password/PIN), *something you have* (phone text, authenticator app — better), *something you are* (fingerprint, face).

**Task 5 — PassSec game** — Elf Robin's three missions, played in-browser. Each ends with a flag you paste back into the room.

### Mission 1 — The Break-In (how attackers try passwords, in order)
Hacking isn't genius; it's working a checklist of the easiest tricks first — like a burglar checking the doormat, then the flowerpot, before forcing a door. The real order attackers try:

1. **Famous password lists** — reused favourites like `iloveyou`, `password123`.
2. **Every word in the dictionary** — the dictionary attack.
3. **Word + a number or year** — e.g. `sunset2019`.
4. **Letter-for-symbol swap** — `password` → `p@ssw0rd` (still on the list; swaps don't save you).
5. **Try every combination** — brute force, the slow last resort.

Worked examples: `sunset2019` is caught at step 3 (word + year). `password` → `p@ssw0rd` is caught at step 4 (swap). `river autumn maple cloud` is a passphrase — no famous match, no single dictionary word, no date/pattern — so only step 5 is left, which on a long passphrase takes effectively forever (adding symbols would harden it further). Then a 20-password test: score was **19/20** — the one miss was `kx9!q`, which *looks* complex but is short, so it falls despite the symbol. Length beats cleverness.

### Mission 2 — The Stalker's Notebook (targeted guessing from OSINT)
A generic wordlist won't crack a careful person, so a targeted attacker reads your public posts and builds a custom guess list from your life — exactly what real pentest/OSINT recon does. **Elf Maya's** public profile leaks: pet `Coco`, "turning 30 next week" (birth year), favourite team `Tigers`, location `Bristol`. That builds guesses like `Coco1994`, `Maya1994`, `GoTigers`, `Bristol!` — and the match is **`Coko1994`** (o→0). The safe choice against this is a long, unrelated passphrase (e.g. `Kettle-Habanero-Violet-Spoon`) that gives the attacker nothing to pivot from.

Profile practice (five guesses each — point is that it takes practice):
- **Elf Jake** (Mustang, Nickels concert, class of 2015, Denver, pizza) → actual password `Bessie2015` — a nickname that wasn't in his obvious posts. Lesson: obvious hobbies aren't always the password.
- **Elf Priya** (wine, pet Milo, ballet, "5 years married", 2019) → `Milo2019` — pet + anniversary year. Common pattern.
- **Elf Tom** (movies, gaming, "state champs 2011", coffee) → `Tom2011` — just his name + a significant year. Hard precisely because he gave little away.

### Mission 3 — The Spare Key (credential stuffing + why MFA wins)
**Elf Sam** reuses one password everywhere. He signs up to a pizza app that gets hacked, leaking `sunshine2015` with `sam.rivera@mail.com`. As the attacker you replay that pair:
- **Email** → access. **Snapgram** → access. **Bank** → fails (he used a different password there). From the email alone you could reset the bank password anyway.
- Sam then sets a **master password** and has the manager generate a unique password per account. Replaying the old leak now fails everywhere.
- **Cloud drive** survived even with the correct stolen password — because it had **MFA**. The verification code went to Sam's phone, not the attacker, so guessing `2015` got nowhere. That's the whole point: MFA stops a stolen password becoming a stolen account.

## Answers
- Intro — Ready to start securing passwords: *No answer needed*
- Which attacker technique reuses the same leaked password across multiple services? `Credential Stuffing`
- What is the name of the error users make when they create passwords such as `qwerty`, `tyuiop`? `Keyboard walk pattern`
- What is the most important best practice you should use in a password? `Length`
- What is the name of the password you can't forget when using a password manager? `master password`
- Flag for **The Break-In**: `THM{REDACTED}`
- Flag for **The Stalker's Notebook**: `THM{REDACTED}`
- Flag for **The Spare Key**: `THM{REDACTED}`

## Key concepts shown

### Example weak passwords (from the room)

| Password | Why it is weak |
|---|---|
| `123456` | Simple numeric/keyboard pattern; #1 most common password globally |
| `password` | A literal dictionary word; on every attacker's list |
| `sarah1990` | First name + birth year; easy to guess from social media |
| `qwerty` | Keyboard walk pattern; instantly crackable |
| `iloveyou` | Common phrase; top 20 leaked passwords every year |
| `Fluffy99` | Pet name + number; personal info and short |

### How attackers get a password

| Attack type | How it works | What it exploits |
|---|---|---|
| Brute Force | Tries every possible character combination | Short passwords with little character variety |
| Dictionary Attack | Tests a pre-built list of common words, phrases and leaked passwords | Dictionary words, common substitutions, predictable patterns |
| Credential Stuffing | Replays stolen username/password pairs on other services | Password reuse across accounts |

`123456` falls to brute force in under a second. `password` is one of the first entries in any dictionary list. If Frosty used `snowflake123` on SleighTrack *and* his personal email, one breach gets both through credential stuffing.

### Fixing a weak password, step by step

```
Start:                     dragon
Step 1 - make it longer:   dragoncastlefirekingdom
Step 2 - unpredictable:    marbletrumpetcactusrailway
Step 3 - add complexity:   m4rbl3-Trump3t-c4ctu5-r4i1W4y@#!
```

- Step 1: length is the single most important thing. Every extra character multiplies the combinations.
- Step 2: the four words in step 1 are related, which is a pattern an attacker expects. Use random, unrelated words, ideally picked by a tool or dice, not by you.
- Step 3: symbols as separators, plus numbers and special characters. Don't rely on this alone: predictable swaps like `password` -> `P@ssw0rd!` are tried automatically by cracking tools.

### MFA factors
```
Something you know  -> password or PIN
Something you have  -> phone text, authenticator app, hardware key
Something you are   -> fingerprint or face
```
Steal one factor and you're still locked out.

## Lessons
- Length and randomness do the heavy lifting. Complexity is the finishing touch, not the fix — `kx9!q` is "complex" but short, and it falls.
- Attackers work a checklist cheapest-first; brute force is the last resort, not the first. A long passphrase pushes them to that last resort.
- Targeted attackers build a wordlist from your public posts (pet, birthday, team, town). A passphrase of unrelated words gives them nothing to pivot from.
- One account = one password. Reuse turns one breach into many (credential stuffing); a password manager makes unique passwords practical.
- A strong password can still be phished or leaked. MFA is what stopped the cloud drive falling even when the password was correct — turn it on everywhere that matters.
