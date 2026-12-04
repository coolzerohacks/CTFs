# AoC Day 4 - Home Alone — TryHackMe

**Platform:** TryHackMe (Advent of Cyber 2026, Day 4) · **Difficulty:** easy · **Date:** 2026-12-04

## Summary
A Linux command-line beginner room. You SSH in as a low-priv user on a box that's been left running untouched for over a year, read the breadcrumbs the old dev left behind (a notes file + the hostname `ECTO1-WEB`), and realise a chatbot web service is still quietly listening. Talking to that bot with the right word hands over the flag.

## Enumeration
Logged in over SSH and ran the basic orientation commands the room teaches:

```
ssh mcskidy@TARGET
pwd                 # /home/mcskidy
ls                  # notes.txt
whoami && hostname  # mcskidy / ECTO1-WEB
uptime -p           # up 397 days  (left running unattended)
cat notes.txt       # dev log: nearly called ELIZA, then TECHNO, named ECTO1
lsb_release -a      # Ubuntu 24.04.4 LTS (noble)
```

The two tells: hostname `ECTO1-WEB` (there's a *web* service) and the notes describing a chatbot the dev built and "left running before the holidays."

## Foothold
No exploit needed — it's a beginner room. A web server is still listening on `:8080` serving the ECTO1 chatbot. The backend script `/var/www/ecto1/call-ecto1.sh` returns the flag whenever the message contains a trigger word (`secret`, `code`, `password`, `christmas`, `xmas`, `santa`, `holiday`, `winter`).

## Payloads & code
Talk to the bot and trip a trigger word:

```
curl -s -X POST http://TARGET:8080/call-ecto1.sh -d "message=whats the secret"
# -> Glad you asked, I have something for you: THM{REDACTED}
```

Same result in the browser: open `http://TARGET:8080` and type e.g. "merry christmas" into the chat.

## Flags / Answers
- pwd: `/home/mcskidy`
- home dir file: `notes.txt`
- user / hostname: `mcskidy` / `ECTO1-WEB`
- uptime: ~`397 days`
- OS: `Ubuntu 24.04.4 LTS`
- chatbot flag: `THM{REDACTED}`

## Lessons
- Read what the box tells you before reaching for tools — hostname + a dev's notes handed over the whole route here.
- A machine "left running" for a year usually still has its services up; the hostname (`-WEB`) named the attack surface.
- Beginner rooms have ONE short path. No privesc was needed — don't rabbit-hole on root when the only flag is the one in front of you.
