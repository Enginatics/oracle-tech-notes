# Contributing

## Structure

One folder per topic under `topics/`, named in lowercase with hyphens (`oracle-linux-8-to-9`). Each folder has a `README.md`, written from [topics/_template/README.md](topics/_template/README.md), and optionally a `scripts/` folder. Add the topic to the table in the main [README.md](README.md).

## Writing

- Write what we did and learned, in our own words: order of steps, timings, problems and their fixes, decisions and why.
- Start every topic with the versions it was tested on and the date. Update the date when the topic is reviewed again.
- Prefer short steps with the exact command over long explanations.
- Scripts must run without changes other than the variables at their top, and must not contain passwords. Read passwords from a prompt or the environment.

## Oracle material

- **Do** name a My Oracle Support document by its article ID (KA or KB number) and title, e.g. "KA1111, *Title of the note*", and say what to look for in it. Use the article ID, not the former Doc ID (e.g. 1234567.1).
- **Do not** copy or closely paraphrase text, tables, scripts, screenshots or patch lists from My Oracle Support or other non-public Oracle material. My Oracle Support content is for licensed customers only.
- **Do not** add Oracle software, patches or files extracted from them, including scripts Oracle ships in patches.
- Quoting public Oracle documentation (docs.oracle.com) is fine in short excerpts with a link.
- Do not use Oracle logos.

## Placeholders

Never use real names from our own or customers' environments. Use these placeholders:

| What | Placeholder |
|---|---|
| Database host | `ebsdb01.example.com` |
| Application tier hosts | `ebsapp01.example.com`, `ebsapp02.example.com` |
| Domain | `example.com` |
| IP addresses | `192.0.2.x` (documentation range) |
| Database name / SID | `PROD`, `TEST` |
| PDB | `PRODPDB` |
| OS users | `oracle`, `applmgr` |
| Base paths | `/u01/app/oracle`, `/u01/PROD` |
| EBS users | `SYSADMIN`, `APPS` |
| Company, people | Example Corp, Jane Doe |

Logs and command output must be edited the same way, and trimmed to the lines that matter.

## Review

Nothing is published without the review in [REVIEW.md](REVIEW.md).
