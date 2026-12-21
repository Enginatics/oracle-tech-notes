# CLAUDE.md

This is a public repository of Enginatics technical notes on Oracle E-Business Suite and its platforms (structure and conventions in `README.md` and `CONTRIBUTING.md`). Everything in it is published, so the rules in `REVIEW.md` apply to every file you write.

## Writing a topic

- Work on a local branch `draft/<topic>`; never push it. Merge to `main` only by squash merge after the second review in `REVIEW.md`, and only when the maintainer asks.
- Start from `topics/_template/README.md`. Fill in "Tested with" and "Last reviewed" only with facts the maintainer confirms.
- Material from internal sources (runbooks, support tickets, customer files, logs) may be used as a basis, but rewrite it: replace every name, host, path and number with the placeholders in `CONTRIBUTING.md`, and leave out anything that identifies a customer.
- My Oracle Support: refer to a note by its article ID (KA or KB number, e.g. KA1111) and title only. Never copy or closely paraphrase its content, even if it is in an internal file you have read.

## Before committing

Run through the checklist in `REVIEW.md` and report anything that does not pass. Search the diff for hostnames, IP addresses, e-mail addresses, `enginatics` outside the README and LICENSE files, and words that look like customer or person names.

## Never

- Push anything, create or change the GitHub repository, or make it public without the maintainer's explicit request.
- Add Oracle software, patches or files extracted from them.
