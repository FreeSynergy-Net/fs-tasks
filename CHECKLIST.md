# Checklist: fs-tasks

These are the open items of this repo.

- [ ] 14.12. Text objects: the forms host (fs-kernel-forms, `crates/fs-forms-exchange/src/read.rs`) reads only `[[message]]` rows (one row per key per language); it lacks a reader for `[[text]]` rows (one entry per meaning with `map = { en, de }` or `common = "<id>"`, CUT-text-objects.md section 3.3). Until it exists, `forms/board.toml` and `forms/T1-task-list.toml` keep the `[[message]]` rows (88 keys: 18 + 12 + 12 + 17 + 14 + 15, each with de and en).
- [ ] 14.12. Text objects: the shared common text set (`common.new.verb`, `common.delete`, `common.cancel` ...) lacks an owner crate and a catalog (fs-components-words, packages TX-1 to TX-3); the program texts "New" and "Delete" of the board cannot refer to it yet.
- [ ] 14.12. Text objects: the tool `fs-release texts fold` (TX-6) lacks; it would turn the `[[message]]` rows of this repo into `[[text]]` rows and replace shared words by `common` references.

Prepared with the help of an AI assistant (Claude).
- [ ] 21.12. Acceptance 11c items still open · the due time zone check (timeZone not the machine zone) and column as free text were open after 11c
- [ ] 21.12. Acceptance picture for names · card shows the name; hidden shows "not shown", deleted shows "deleted person", a stopped person service shows "source unavailable", and the picker offers "choose me"
- [ ] 21.12. Assignment share and units for planning · share applies to both slots, units applies to time only, calendar duration computed never stored
- [ ] 21.12. Backup in the tasks program (smallest step) · planning store goes to the Storage Box sub-account; commands "save now" and "check last backup" in the host; questions as question@1.0.0; CI runs a real check and restore plus a mutation test; screenshot needed
- [ ] 21.12. Blocked-by text as arrows and a blocked column · Waits-on text in a task becomes an arrow and a blocked column
- [ ] 21.12. Board filtering: a card shows on every board · with two boards, a new card appears on both because the board label is optional; the create dialog and planning 0.2.1 keyword are pending
- [ ] 01.01. `forms/board.toml` is format 3 (`schema = 3`); the newer description `forms/T1-task-list.toml` is format 4: move the board description to format 4 (the elements, as `forms/T1-task-list.toml` and the calendars description write them) and prove with the reader of fs-forms-exchange that it is accepted; the run-3 build showed an empty left sidebar, an orange "parts are locked" strip and the planning heartbeat reporting an old version (check again with the floors of this branch)
- [ ] 21.12. Board is only a view; properties stay with the object · Board columns can come from a workflow or a plain list; properties (priority, responsible) belong to the object; the workflow owns only transition rules
- [ ] 21.12. Board rename and delete in list and swimlane views · a question to answer before the tag: are board rename and delete blocked in the list and swimlane views (decision needed)
- [ ] 21.12. Board selection order · The first board selected is the first in name order, not the first or last created; a rule must be decided (decision needed)
- [ ] 21.12. Board sources from the board module · the task program reads board sources from the board module and sends edits to planning; quick-add waits
- [ ] 21.12. Break of the person-owner lookup in tasks · Moving to a per-program profile model breaks every user of the shared "me" lookup; a small breaking change per program
- [ ] 21.12. Checklist and kanban and Gantt views in the program · the checklist with both percents, kanban and Gantt views in the forms of the program
- [ ] 21.12. Checklist view in tasks: simple list to tick off, no kanban needed
- [ ] 21.12. Claim and release commands for tasks · task.claim and task.release as commands; by taken from the person of the connection; bot or AI gets forbidden (help portal H1, must-rule 4); offline reservation as Offer; first claim is a receipt, second is a conflict
- [ ] 21.12. Column field is free text, no choice list · the column is typed as an id that nothing shows (todo, doing, done, closed); "After card" and "Before card" are free text too; the choice list needs Writer::page
- [ ] 21.12. Column typed by its shown name is rejected · typing "In progress" instead of the id gives form-source-rejected
- [ ] 21.12. Combobox wrapper missing in the product · All task descriptions use a plain select; typing does nothing; the wrapper works only in a changed probe description
- [ ] 21.12. Completion name may already exist · Check the interface crate before naming a task type Completion
- [ ] 21.12. Effective cost calculator per cost object · a pure calculator computes planned values per slot and duration from work and units, used by bars and load view
- [ ] 21.12. Empty-state new-task button only with the real planning module · the sample data has no page permission, so the button shows only with real planning
- [ ] 21.12. First BPMN import test on our workflow files · Use our own release workflow YAML files as the first BPMN import test
- [ ] 21.12. Follow-up 1.3.0 tasks layouts · Re-link the tasks layouts to the new channels (dead bindings for progress, grouping and priority, plus the readme), and bind four frontends to the new channels; built on branches but not landed; the column limit without slot goes to a later card; the classic frontend binds six fields the service does not know, so a list goes to the attachment package. (started)
- [ ] 21.12. Give every workflow all its states · Workflows must contain requested, waiting for decision, in review, paused, cancelled, done and archived states
- [ ] 21.12. Grid and table as forms of one tasks module; workflow view urgent · Decision of 29.11.: grid and table are two forms of the same module; the workflow view is needed soon so own work is visible
- [ ] 21.12. Honest board status · A task shows "in progress" only while an agent really works on it; a finished agent sets its own card to done with a note; a paused task is set back to open with a note; the coordinator checks the board on each round
- [ ] 21.12. Import of external issues as read-only tasks · Issues from a code host shown read-only beside the file tasks; open formats only, no writing in foreign repositories
- [ ] 21.12. Lane label shows a key · a lane head of a reference grouping must draw the referenced name, not the person id; planning lane type does not declare a target, the grouping channel decides
- [ ] 21.12. Lossy export limits per standard · JSON calendar tasks have no reason field (vendor property planned); iCalendar to-do has no failed or skipped state; skipped has no standard field
- [ ] 21.12. M14: styles/*.tokens.json, CSS move or JSON exception (DTCG) · Not in the package until decided; the files are in the archive styles/ folder. (decision needed)
- [ ] 21.12. M8: host hint "service does not respond" (F-017) · Check whether it exists; otherwise host data plus form.
- [ ] 21.12. Notes as appended history instead of overwriting
- [ ] 21.12. Only board is declared as frontend; list, day and board-* stay in the program package, against the rule that the program package holds no frontend · own card
- [ ] 21.12. Outcome registry with two percents · Outcomes (done, failed, cancelled, skipped) as objects with progress mapping and facts required; complete percent and ended percent shown together; cancelled, skipped and failed record why and where
- [ ] 21.12. Per-board card number · A fixed counter per board gives each card its number at creation, never taken from its position; no standard exists; last in order.
- [ ] 21.12. Person fields and field names in the tasks program · branch with words for field names, unreviewed, no CI; next program to bring ready
- [ ] 21.12. Plan order of the tasks cut · Order: cut, then Markdown format and file target, git target, the views, access tags, BPMN module and workflow view, UML module last
- [ ] 21.12. Planning contract version range for tasks columns · planning contract range must be the catalog version, not crate version; tasks sets planning >=0.1.0,<0.2.0 now; planning 0.3.x bump held until pair person/planning 0.3.1 (decision needed)
- [ ] 21.12. Priority numbers and grouping for tasks · Tasks get a priority field from 0 to 9 (the JSCalendar priority scale) and categories, keywords and relatedTo for grouping; check the existing tasks_v2 work first; the priority is a guide, not a rule that forces strict order
- [ ] 21.12. Progress bar per task from sub-tasks · A progress value per task from its sub-tasks, and one number for what is left to complete a repository
- [ ] 21.12. Quick-entry binding in the form: task.create and task.delete are already supplied by planning · Binding of the quick entry in the form still to be built
- [ ] 21.12. Reader of checklist files as first consumer · The wiki's generated repo pages reading open items from origin become the first consumer of the binding, not a second parser
- [ ] 21.12. Repeat tasks from completion, with checklists · Recurring tasks repeat from the day they were completed; checklists are supported
- [ ] 21.12. Repository board view and tree for sub-tasks · Board of one repository, tree view for sub-tasks, add, edit, tick and move
- [ ] 21.12. Runner for program workflows does not exist yet · the runner is fs-tasks runner; the serverless workflow YAML format for the FS profile is open (fs-tasks forms README); workflow W1 can only run with it
- [ ] 21.12. Search in the tasks program · planning adapter on ObjectQuery (contains over title, description, keywords), catalog/search.toml, host search command with search field and results as rows; click opens the task; forms only, no code; screenshot needed
- [ ] 21.12. Seed data lacks priority and estimated values · Sample data is missing these fields
- [ ] 21.12. Separate frontend files for style, density, grouping and list (bug) · Plain, work-in-progress, swimlane, list and day frontends are separate files and should be variants or views of one frontend
- [ ] 21.12. Show workflow stations as swimlanes in fs-tasks · Every workflow station is one lane, cards show their state; the first lane holds open tasks, the last lane holds done, archived, paused and cancelled (more to discuss)
- [ ] 21.12. Stop waits for a service with its own Underway, decide at bundle review · A service that creates its own Underway is not waited for at stop; only the docs forbid it; decide at the bundle review (decision needed)
- [ ] 21.12. Swap owner to not-set-up-yet decorator · The tasks module owner line must move to the not-set-up-yet decorator, one swap per module
- [ ] 21.12. Task cost as two named slots, time and value · time slot always holds the time kind and is never overwritten; value slot takes a kind chosen from the registry; switching value kind refuses with the list of values that would be dropped
- [ ] 21.12. Task form field for weather dependency · The task form gets a "depends on weather" field picking from the shared condition set and shows the state badge
- [ ] 21.12. Task links to commit, branch, CI run and verdict · Done means the landing commit is named
- [ ] 21.12. Task list offers read and edit at window scope · description only, start in read mode
- [ ] 21.12. Task outcome name Outcome already exists · Use TaskOutcome for the task ends; the existing names are in texts, a module test fake and the starter (decision needed)
- [ ] 21.12. Task program declares the person module and the assignee field · the program description declares the person module and the assignee field on card and detail; the outdated comment saying cards do not show people in charge must be fixed
- [ ] 21.12. Task time zone not shown on card, detail or edit dialog · A task's own time zone is not visible on card, detail area or edit dialog; the comment in forms/board.toml says the opposite
- [ ] 21.12. Task view lines are never enabled (bug) · Four view lines and four view entries exist but no placement names them, so every view shows "coming soon"
- [ ] 21.12. task.edit and task.delete actions on rows · Part of crud-bind part 2 for the task board
- [ ] 21.12. Tasks invisible after deleting the last board · the inference is that tasks stay stored but cannot be seen until a new board exists; not walked yet (decision needed)
- [ ] 21.12. Tasks lane cards · typed task references in the task plan (conditional), declare type in forms; a missing components file
- [ ] 21.12. Tasks lane objects for the board · the lane object and the lane commands (LN-1 landed as b9705fb9); add-lane, lane settings, and the lane factor for the time bars are open (started)
- [ ] 21.12. Tasks program lacks the settings declaration file and its menu entry "Einstellungen" (step E3 and the acceptance E4 of the settings work) · The acceptance: menu, form, set a value, the value takes effect.
- [ ] 21.12. Tasks settings file settings.json holds a value that belongs in the database (ADR 0100 item 13) · Move the value to the database.
- [ ] 21.12. Tasks Windows first target: installable and startable under Windows (unsigned, named so) · open
- [ ] 21.12. Tasks: board.toml duplicated in fs-tasks and the board frontend (byte-equal) · one source only; the weak dependency (Recommends of the standard frontend) comes after
- [ ] 21.12. Templates for a new program's checklist · "New program idea" creates the repository's first checklist with standard sections
- [ ] 21.12. text-object cards in the wrong checklist · Three text-object cards in the fs-tasks checklist change other repos; they move to the checklists of fs-kernel-forms (reader for text blocks), the words component owner and fs-tool-release, with a pointer line in fs-tasks
- [ ] 21.12. Time bars and load calculator read the lane factor · projected time in a lane equals item estimate times lane factor; calculators stay pure functions
- [ ] 21.12. Two lines for one subject: participants and assignee · both fields name the people in charge; decide whether they are one concept (decision needed)
- [ ] 21.12. Two or more boards: none selected, cards mixed · at start with two boards no board is chosen, all cards of all boards appear (once per board), and a new task fails with form-source-bad-arguments
- [ ] 21.12. Update in the tasks program (smallest step) · planning n goes to n+1 over PackageKit in a Fedora container; remote check U1; host restarts the module; read-only guard; negative test with a changed repomd.xml
- [ ] 21.12. Views over one task set · Checklist with percent, kanban, workflow, Gantt and UML views, one trait with one kind per view
- [ ] 23.12. The task list over the module task (`forms/T1-task-list.toml`, frontend `tasks-list`, written) needs: the module served by the host and the starter (the module tag v0.1.1 exists), the natives of the module 0.2.0 (end, assign and set-progress come back in the form that requires it), steps (`checklist`) and dependencies (`tree`) in the detail, the board view over the module task instead of planning (`forms/board.toml` keeps reading planning until then).
- [ ] 23.12. View switch as a tabs frame · the two views (board, checklist) become two child places of one `tabs` frame in the form file, its `set = { from = "places", active = { setting = "program.tasks.start-view" } }` (cut: an internal working paper, not public); `from = "places"` is built by forms 0.22.0; the program waits for it, then replaces the table `[[view]]`
- [ ] 23.12. TC-2 Checklist VIEW in Tasks (cut: an internal working paper, not public): second page `checklist` over the same rows, the tick wired to `task.end` (fs-module-task, built locally); waits for the tabs frame (TC-3) and the published task module
- [ ] 23.12. TC-3 View switch: see the card "View switch as a tabs frame" above (forms 0.22.0)
- [ ] 23.12. TC-4 Two percents shown in the checklist view: the computed form `task-completion@1.0.0` lives in fs-module-task (card there); needs the sheet key for computed forms 
- [ ] 23.12. TC-5 Markdown task-list format: owner: the format lane, repository fs-format-markdown-tasks (card WR-7 there), pointer only
- [ ] 23.12. TC-6 to TC-8 (sync module over storage kinds, pilot of one repo's CHECKLIST.md as a binding, central board over all repos): lead repository is the future fs-module-sync (not created); pointer here; wait for the index chain; TV-3/TV-5/TV-6/TV-9 an internal working paper (not public)
- [ ] 23.12. PIPE instead of a lane object (user decision 23.12.2026 yes, shape decided 23.12.; replaces all earlier texts of this card): the swimlane is NOT a lane object. A BASE PIPE object holds everything shared: limit, status, kind filter, items and the words put, take next and move. THREE KINDS extend the base and redefine NOTHING from it EXCEPT where they differ: the usual case is the order, i.e. the answer to "which is next" (queue: first in, first out; stack: last in, first out; bag: no order, next is empty and the view says so, not an error), but a kind may override any other part of the base (for example the limit rule or a word like put) if its behaviour is really different. Everything else comes from the base unchanged. A kind can be CONVERTED into another kind without moving its items, because the base data is the same. A later fourth kind, "ordered by a field" (any typed field, ascending or descending; covers priority and due date), is a new extension and needs no change to the base. Board columns ARE pipes; the swimlane is only a view layout over pipes. Replaces the Lane object of an internal working paper (not public) (stored lane record, colour, rank, limit, cost fields, rollup, lane.delete in fs-module-planning, landed 5b663e13); the colour stays a primitive of the view layout, measures/rollup move to the pipe or the view (decide in the cut). Labels are text objects ("queue (first in, first out)", "stack (last in, first out)", "bag (no order, pick by hand)"). Each kind needs a kit row. Card only, work NOT started; next: an Opus cut (base fields, the three overrides, conversion rule, the move of the planning lane code, the sheet conversion with the board module owner), rows by the advisors; lead repository: the board module (fs-module-board), pointers here and in fs-module-planning

## Cards from the old central list (audit 23.12.2026; triage by the owner)

### Chain forms/scaffold (V0, 1)
- [ ] M7: Add `forms/next.toml` with the Today, Ready and Blocked views, based on the old next_view code; report missing attributes to the program owner.

### Checks before V1 (8b)
- [x] 23.12. Migrate fs-tasks forms board.toml, list.toml and day.toml from format 1 to format 3, which the new fs-forms requires.

### Converting every program (blueprint and forms, no own code)
- [ ] Ship tasks as the V1 pilot program.

### Programs (6)
- [x] 23.12. Remove all hand-written code from tasks (274 files to 0) and release the result.

### Scaffold and blueprint (2)
- [x] 23.12. Unblock the fs-tasks publish: add a blocklist, bound planning's person dependency, tag starter v0.0.13 and tasks v0.0.16, and fix the signer doc and the release-signing reviewer.
- [x] 23.12. Fix the existing blueprint findings in fs-tasks and fs-people: talk-not-found, file-unowned, code-in-program and layout-not-found for forms/list.toml.
- [x] 23.12. Finish the tasks code removal: delete -local and -testdata once fs-people is on fs-types v0.0.4, drop -cli from the contract, and move -app into forms/*.toml.
- [x] 23.12. Land tasks-columns (lanes to the columns slot) once the fs-settings decision is made; then set starter_min to the starter tag and review the delta.
- [ ] 01.01. Survey of the program against the released modules (planning 0.7.3, settings 0.13.0, task 0.1.1, board 0.1.0): 1. the floors of planning (0.6.0) and settings (0.8.0) moved to the released tags; planning 0.7.0 and settings 0.9.0 and later changed their contract lines (planning 0.7.0 starts on a newer kernel line and the Gantt renderer left `fs-tasks-core`, settings 0.9.0 adopts the 0.7 contract line and later steps move the fs-settings pin): prove in a container run that `forms/board.toml` and `forms/T1-task-list.toml` still read their sources and words (`Items.*`, `task.*`) against these tags; 2. the component entries `board` and `task-card` (0.0.29) are not the released module `board` (0.1.0): check which board the frontend reads and fix the entry; 3. many cards above are older than the module split (planning to task): triage them against the sheet of the module `task` (done, obsolete or still open) in one pass; 4. `[ci] release` in `scaffold.toml` is a key of the retired blueprint: remove it when the tool says the key is gone. 6. (triage 01.01.2027) Cards that only described bugs, packages, releases and branches of the old 0.0.x builds, the old window and its Rust code, the retired blueprint and the Gantt renderer (now outside this repo) were removed; git history keeps them. The container run of point 1 observes the current program again and opens fresh cards from what it shows.
