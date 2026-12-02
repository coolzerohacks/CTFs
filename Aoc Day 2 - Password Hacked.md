# AoC Day 2 - Password Hacked — TryHackMe

**Platform:** TryHackMe (Advent of Cyber) · **Type:** Guided room, static site (no AttackBox, no VM) · **Date:** 2026-12-02

## Summary
McSkidy's SOC flags *unauthorised access confirmed* on SleighTrack, Wareville's gift-tracking system. Someone walked into several elf accounts and changed shipment routes for three regions. The thing they all had in common: terrible passwords (`snowflake123`, `santa`, `wareville1`). The room covers what makes a password weak, how attackers exploit that, how to build a strong one, and why password managers and MFA matter. It ends with **PassSec**, a static-site game with three short challenges, each giving a flag.

Learning objectives (from the room):
- Understand what makes a password weak or strong.
- Build a strong password using known best practices.
- Understand password managers and multi-factor authentication (MFA).

## What each section covered

**Intro** — The SleighTrack story and the learning objectives. No answer needed.

**Task 2 — What Makes a Password Weak** — A weak password is one an attacker can guess, crack or find with minimal effort. Human nature seeks comfort, so we create patterns. The most common errors: keyboard patterns (`qwerty`, `123456`), poor storage (notes, .txt files), personal data (name, DOB), dictionary words, and password reuse (one leak = everything lost). Then three attack types: brute force, dictionary attack and credential stuffing.

**Building a Strong Password** — A strong password rests on three ideas: it's **long**, it's **hard to predict**, and it's **used in only one place**. The diagram puts length at a minimum of 16 characters (8 characters is the old standard). The room takes `dragon` and fixes it one step at a time: longer, then unpredictable, then a bit of complexity.

**Password managers and MFA** — Reuse is the number-one real-world mistake: same key for house, car and office. A password manager generates and stores a unique random password per account; you only remember the **master password**. Options shown: online (1Password) or offline in a local file (KeePass). Even a perfect password is *something you know* and can be phished, so MFA asks for two or more factors from different categories.

**PassSec game** — Elf Robin's static site with three missions: *The Break-In*, *The Stalker's Notebook* and *The Spare Key*. Each one gives a flag. (My screenshots show the menu and the answers, not the gameplay, so the steps inside each mission aren't written up here.)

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
| `123456` | Simple numeric pattern; #1 most common password globally |
| `password` | A literal dictionary word; on every attacker's list |
| `sarah1990` | First name + birth year; easy to guess from social media |
| `qwerty` | Keyboard walk pattern; instantly crackable |
| `iloveyou` | Common phrase; top 20 leaked passwords every year |
| `Fluffy99` | Likely a pet name + number; personal info and short |

### How attackers get a password

| Attack type | How it works | What it exploits |
|---|---|---|
| Brute Force | Tries every possible character combination | Short passwords with little character variety |
| Dictionary Attack | Tests a pre-built list of common words, phrases and leaked passwords | Dictionary words, common substitutions, predictable patterns |
| Credential Stuffing | Reuses stolen username/password pairs on other services | Password reuse across accounts |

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
Something you have  -> phone, authenticator app, hardware key
Something you are   -> fingerprint or face
```
Steal one factor and you're still locked out.

## Lessons
- Length and randomness do the heavy lifting. Complexity is the finishing touch, not the fix.
- Words you choose yourself "feel" random but aren't. Let a tool or dice pick them.
- One account = one password. Reuse turns one breach into many (credential stuffing), and a password manager is what makes unique passwords practical.
- A strong password can still be phished. MFA is what stops a stolen password becoming a stolen account.
