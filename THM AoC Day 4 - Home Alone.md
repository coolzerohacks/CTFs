# THM AoC Day 4 — Home Alone

**Platform:** TryHackMe (Advent of Cyber 2026, Day 4) · **Difficulty:** easy · **Date:** 2026-12-04

## Summary
A "Linux Command Line for Beginners" room. You're handed SSH credentials for the user `mcskidy` and walked through the basic commands for reading a box — `pwd`, `ls`, `whoami`, `hostname`, `uptime`, `cat`, `lsb_release`. The machine (`ECTO1-WEB`) has been left running unattended for over a year with an old dev chatbot ("ECTO1") still listening on port 8080. The flag isn't in a file — you earn it by finding the forgotten service and talking to it.

## Enumeration
Log in with the room-supplied creds and read the box with the taught commands:

```
ssh mcskidy@TARGET
pwd                 # /home/mcskidy
ls                  # notes.txt
ls -a               # .bashrc .profile .sudo_as_admin_successful ...
whoami && hostname  # mcskidy / ECTO1-WEB
uptime -p           # up 397 days
cat notes.txt       # dev log — almost named ELIZA/TECHNO, settled on ECTO1
lsb_release -a       # Ubuntu 24.04.4 LTS (noble)
```

`notes.txt` (the dev log on the box):

```
2025-11-02  starting development / TODO: think of a name
2025-11-09  branching is horrible, might need regex; thought of ELIZA / TECHNO
2025-11-15  named it ECTO1 in the end / TODO: polish the interface
2025-11-16  milk / potatoes / eggs / candy
2025-11-30  leaving everything running before the holidays / TODO: add guardrails
```

The hostname `ECTO1-WEB` + "leaving everything running" is the tell: there's a web service still up. Confirm what's actually listening:

```
ss -tlnp
```

Shows `:8080` LISTEN — the ECTO1 chatbot McSkidy never shut down.

## Foothold
No exploit needed — the service is unauthenticated. The backend (`/var/www/ecto1/call-ecto1.sh`) returns the flag when the message contains any of a set of festive trigger words (`secret`, `code`, `password`, `christmas`, `xmas`, `santa`, `holiday`, `winter`). Talk to it straight from the shell you already have:

```
curl -s -X POST http://localhost:8080/call-ecto1.sh -d "message=whats the secret"
```

Returns: `Glad you asked, I have something for you: THM{REDACTED}`

(Same result in the THM split-screen browser at `http://TARGET:8080` — type "merry christmas" into the chat.)

## Privilege escalation
Not required. `mcskidy` does have `(ALL) NOPASSWD: ALL` in sudo, but there is no root flag — this is a beginner command-line room and the only flag is the chatbot one.

## Payloads & code
The only "payload" is a festive chat message to the forgotten bot:

```
curl -s -X POST http://localhost:8080/call-ecto1.sh -d "message=whats the secret"
# any of these trigger words also work:
# secret | code | password | christmas | xmas | santa | holiday | winter
```

## Flags / Answers
- pwd: `/home/mcskidy`
- home directory file: `notes.txt`
- user / hostname: `mcskidy` / `ECTO1-WEB`
- uptime: `397 days`
- OS: `Ubuntu 24.04.4 LTS`
- flag (ECTO1 chatbot, :8080): `THM{REDACTED}`

## Lessons
- The hostname and a throwaway note ("leaving everything running") were the whole clue — read the box's own words before reaching for tools.
- A flag isn't always a file. `ss -tlnp` to find a listening service you didn't know about is the honest route to the port, not a magic number.
- Unauthenticated internal services left running "just for the holidays" are exactly how real boxes get owned.
