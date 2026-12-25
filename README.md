# FreeSynergy module donation

Planned module: donated work. A person who has spare computing time or a platform others lack (for example a Windows machine) offers it; a job from a project runs on that machine, inside a sandbox, and the result and a signed record of how it was produced come back as a result on the job.

**Status: sheet only (0.1.0, a working version).** The module is two files at the root, `commands.toml` and `metainfo.xml` (no Rust): the kinds WorkJob and WorkAttempt as data. It declares no command yet; the natives (announce, claim, return, enrol, revoke, withdraw, overrule), the field `result`, the offer kind, the sandbox and the signed job list are not built (see CHECKLIST.md).

What it will do:
- Sheets for a job, an attempt on a job, and an offer of work.
- Pure decisions (is the gift free of reciprocal intent, is the result independent of the holder, is it accepted) that every other part asks.
- No pay and no credits for help: a thank-you message is fine; money gifts are never a payment for help.
- A giver switches this on per chosen project; the default is off.

This repository holds no code. Open work: [CHECKLIST.md](CHECKLIST.md).

Parts of this repository are written with AI assistance (Claude, by Anthropic); every change is reviewed before it lands.
