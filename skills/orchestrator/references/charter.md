# Charter Contract

`.orchestrator/<run>/charter.md` holds the run's rules. The Orchestrator writes it at run start, shows it in its first report, and amends it in place when the human changes a rule. If you change your mind mid-run, you edit one file.

## Sections

1. **Host.** The capabilities this host has, from [the host binding](hosts.md), and the tool for each.
2. **Repos.** Per repo: local path, default branch, git host.
3. **Merge style.** Squash, unless the repo requires another style.
4. **Required checks.** Per repo: the CI checks and the review that must be clean on the reported commit.
5. **Deploy targets.** Per repo, in deploy order: target, deploy command, guard command, and `autonomous` or `human gate`.
6. **Secret stores.** Where secrets live and the command that reads and writes each.
7. **Human gates.** The four gates of the skill plus any the human adds.
8. **Model settings.** Model and options for Tracks and for Workers.
9. **Test identities.** Accounts Workers use for live verification, by store reference, never by value.
