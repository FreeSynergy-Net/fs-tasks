# Checklist: fs-tasks

These are the open items of this repo.

- [ ] 14.12. Text objects: the forms host (fs-kernel-forms, `crates/fs-forms-exchange/src/read.rs`) reads only `[[message]]` rows (one row per key per language); it lacks a reader for `[[text]]` rows (one entry per meaning with `map = { en, de }` or `common = "<id>"`, CUT-text-objects.md section 3.3). Until it exists, `forms/board.toml` and `docs/folded-views/*.toml` keep the `[[message]]` rows (88 keys: 18 + 12 + 12 + 17 + 14 + 15, each with de and en).
- [ ] 14.12. Text objects: the shared common text set (`common.new.verb`, `common.delete`, `common.cancel` ...) lacks an owner crate and a catalog (fs-components-words, packages TX-1 to TX-3); the program texts "New" and "Delete" of the board cannot refer to it yet.
- [ ] 14.12. Text objects: the tool `fs-release texts fold` (TX-6) lacks; it would turn the `[[message]]` rows of this repo into `[[text]]` rows and replace shared words by `common` references.

Prepared with the help of an AI assistant (Claude).
