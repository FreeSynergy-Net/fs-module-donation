# Checklist: fs-module-donation

Open items to complete this repo. Tick the existing line when done.

- [x] 22.12. DN-0 Facts gathered (attestation crates, rebuild verification, container control, small sandbox runtime, the resource module's offer shape)
- [x] 22.12. DN-1 Paper: command keys, doors and leaf decisions as rows, with both advisors' security rows (draft r4)
- [x] 25.12. DN-2a Sheets `WorkJob` and `WorkAttempt` (0.1.0, no natives declared)
- [ ] DN-2b Sheet `WorkOffer` and the kit rows of the sheets; needs the resource offer sheet on the object layer (no second offer shape)
- [ ] DN-2c `extends Task` for both kinds: the tool says `unknown-parent` for a parent kind of another module (fs-blueprint commands); until it resolves one, each kind carries its own title and description
- [ ] DN-2d Field `result` of an attempt (digest, attestation, report, artifacts, machine, written once) TOGETHER with the native that writes it and a sight rule AT THE DOOR (only the giver of the attempt reads it until the job's decision), with kit rows; a field hidden only by a form is no protection
- [ ] DN-2e The natives by key (job.announce, attempt.claim, attempt.return, machine.enroll, machine.revoke, job.withdraw, job.overrule) after an unfreeze of this repo with two advisor rows; list only words that have a handler
- [x] 25.12. German texts (texts/de.mf2): Haiku translation of texts/en.mf2 (proofreading later)
- [ ] DN-3 `sandbox.run` Linux backend, then a security look; Windows and macOS later
- [ ] DN-4 Build module: a run started for an attempt, inside the box, artifacts to files, attestation through the in-toto format package
- [ ] DN-5 Acceptance leaves and `build.reproduce` against the CI digest
- [ ] DN-6 Job list package (catalog kind `work`) and source entry; the giver's fetch and fit
- [ ] DN-7 Program `fs-donations` forms (tracked in that repo)
- [ ] DN-8 Full test and security review before the first release
- [ ] `WorkOffer` waits for the resource offer sheet (card at fs-module-resource, written with the first code commit): no second offer shape
- [ ] Kit rows: gift floor (no reciprocal intent); independence per holder; enroll refused for AI and bots, key never leaves the vault; result hidden from other givers until the decision; overrule refused for the result's own giver; write-once result; revoke voids open attempts; unverified list shows nothing; machine actor refused any other word; `job.announce` refused for a machine; a giver sees only their own attempts; `attempt.return` on a voided or expired attempt is refused and writes nothing
- [ ] Platform rule: the leaf decisions stay pure (no OS, no clock, no network; facts come in as values) so they build for wasm and iOS
- [ ] 25.12. K1 The trash and versions words of the kind `work-jobs` are not marked human_only (today `ai_access = "no"` covers them); mark them when the natives come
- [ ] 25.12. K2 `inputDigest` is free text: it must become a checked digest kind before any native reads it
- [ ] 31.12. Kit row of the attempts: a second human who does not own an attempt gets nothing from get, list, count, search, feed, links and export (the kind has NO `sees` key, owner only); it is a row of the module kit, written with the first native that makes an attempt
- [ ] 31.12. The reveal: a `sees` that widens an attempt to the announcer of its job at the decision, only together with the native that decides and the field `result`
- [ ] 31.12. NATIVES THE PROGRAM fs-donations NEEDS (forms DN-7 "What I give" and "What we ask for"), in the order the first visible step needs them: 1. `machine.enroll` (human_only; the giver's machine actor, key in the vault, permit profile claim + return only) and `machine.revoke`; 2. `job.announce` and `job.withdraw` (human_only, group right `donation.announce`); 3. `attempt.claim` and `attempt.return` (machine actor only; lease, one attempt per giver and job, result written once); 4. `WorkOffer` on the resource offer sheet (the form "What I give": projects, work kinds, limits; default off); 5. `job.overrule` last. The forms of the program show jobs, attempts and enrolled machines with the 0.1.0 kinds only until these exist (sample data).

