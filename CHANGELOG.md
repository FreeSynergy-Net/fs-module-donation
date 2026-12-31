# Changelog

Version = tag.

## 0.1.0

Released 31.12.2026.

Working version, only lightly tested, may change.

- Added (written with AI help, Claude Sonnet 5.5): the module is a SHEET (`commands.toml` + `metainfo.xml` at the root, no Rust): the kinds `work-jobs` (WorkJob: project, kind of work, input digest, trust profile; created, changed and deleted only by a person) and `work-attempts` (WorkAttempt: job, giver, machine, lease, state; no write word at all, a giver sees only their own attempts). They carry their own title and description; `extends Task` follows when the tool resolves a parent kind of another module.
- The kind `work-attempts` has no `sees` key: every attempt is read by its owner alone until the decision-time reveal exists (AI-written, Claude Sonnet 5.5); the workflow callers move to the accepted tool rev f40a552b.
- No command is declared yet: the natives (announce, claim, return, enrol, revoke, withdraw, overrule), the field `result` with its sight rule at the door, the kind `WorkOffer`, the sandbox and the signed job list come in later releases (see CHECKLIST.md).
