# Checklist: fs-module-donation

Open items to complete this repo. Tick the existing line when done.

- [x] 22.12. DN-0 Facts gathered (attestation crates, rebuild verification, container control, small sandbox runtime, the resource module's offer shape)
- [x] 22.12. DN-1 Paper: command keys, doors and leaf decisions as rows, with both advisors' security rows (draft r4)
- [ ] DN-2 Sheets `WorkJob`, `WorkAttempt`, `WorkOffer` and their kit rows; needs the Task kind released and the resource offer on the object layer
- [ ] DN-3 `sandbox.run` Linux backend, then a security look; Windows and macOS later
- [ ] DN-4 Build module: a run started for an attempt, inside the box, artifacts to files, attestation through the in-toto format package
- [ ] DN-5 Acceptance leaves and `build.reproduce` against the CI digest
- [ ] DN-6 Job list package (catalog kind `work`) and source entry; the giver's fetch and fit
- [ ] DN-7 Program `fs-donations` forms (tracked in that repo)
- [ ] DN-8 Full test and security review before the first release
- [ ] `WorkOffer` waits for the resource offer sheet (card at fs-module-resource, written with the first code commit): no second offer shape
- [ ] Kit rows: gift floor (no reciprocal intent); independence per holder; enroll refused for AI and bots, key never leaves the vault; result hidden from other givers until the decision; overrule refused for the result's own giver; write-once result; revoke voids open attempts; unverified list shows nothing; machine actor refused any other word; `job.announce` refused for a machine; a giver sees only their own attempts; `attempt.return` on a voided or expired attempt is refused and writes nothing
- [ ] Platform rule: the leaf decisions stay pure (no OS, no clock, no network; facts come in as values) so they build for wasm and iOS
