# Review before publishing

This repository is public, and Git history is permanent: whatever reaches `main` on GitHub must be treated as published forever. Every new or changed topic is therefore drafted and reviewed locally first.

## Workflow

1. **Draft on a local branch** `draft/<topic>`. Draft branches are never pushed.
2. **Author's check**: work through the checklist below.
3. **Second review**: a colleague who did not write the topic works through the checklist again and approves.
4. **Squash-merge** the branch into `main` (`git merge --squash draft/<topic>`), so that no draft commit reaches the public history, and commit with the reviewer named in the message (`Reviewed-by: Name`).
5. **Push** `main` and delete the draft branch.

If something confidential is ever pushed, do not just delete it in a new commit: it stays in the history. Tell the maintainer at once, so the history can be rewritten and any exposed credential rotated.

## Checklist

### Confidential information

- [ ] No real hostnames, domains, IP addresses, SIDs, database names, paths, OS or EBS user names, from our own environments or customers'. Only the placeholders in [CONTRIBUTING.md](CONTRIBUTING.md).
- [ ] No customer names, and no details that point to a customer (industry and country together, database size, number of users, project dates).
- [ ] No passwords, keys, tokens, license or CSI numbers, support account or service request numbers.
- [ ] Logs, screenshots and command output edited to placeholders, including window titles, prompts and URLs in screenshots.
- [ ] No internal processes, tools or infrastructure details beyond what the topic needs.

### Oracle material

- [ ] No text, tables, scripts, screenshots or patch lists copied or closely paraphrased from My Oracle Support. References name the article ID (KA or KB number) and title only.
- [ ] No Oracle software, patches or files extracted from them.
- [ ] Quotes from public Oracle documentation are short and linked.
- [ ] No Oracle logos; trademarks used only to name the products.

### Quality

- [ ] "Tested with" and "Last reviewed" are filled in and true.
- [ ] Commands and scripts were run as written, on the versions named.
- [ ] No statements about Oracle support policy, licensing or dates that we cannot back up with a public source.
- [ ] The topic is listed in the main README.
