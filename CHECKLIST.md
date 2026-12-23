# Checklist: fs-tasks

These are the open items of this repo.

- [ ] 14.12. Text objects: the forms host (fs-kernel-forms, `crates/fs-forms-exchange/src/read.rs`) reads only `[[message]]` rows (one row per key per language); it lacks a reader for `[[text]]` rows (one entry per meaning with `map = { en, de }` or `common = "<id>"`, CUT-text-objects.md section 3.3). Until it exists, `forms/board.toml` and `docs/folded-views/*.toml` keep the `[[message]]` rows (88 keys: 18 + 12 + 12 + 17 + 14 + 15, each with de and en).
- [ ] 14.12. Text objects: the shared common text set (`common.new.verb`, `common.delete`, `common.cancel` ...) lacks an owner crate and a catalog (fs-components-words, packages TX-1 to TX-3); the program texts "New" and "Delete" of the board cannot refer to it yet.
- [ ] 14.12. Text objects: the tool `fs-release texts fold` (TX-6) lacks; it would turn the `[[message]]` rows of this repo into `[[text]]` rows and replace shared words by `common` references.

Prepared with the help of an AI assistant (Claude).
- [ ] 21.12. .desktop file and icon missing from the published package · The desktop file and icon were in the 0.0.13 probe build but not in the published fs-tasks 0.0.14; the desktop file belongs to the program package; cause still to be proven
- [ ] 21.12. Acceptance 11c items still open · the due time zone check (timeZone not the machine zone) and column as free text were open after 11c
- [ ] 21.12. Acceptance of package 0.0.16 (N2) still missing · check that 0.0.16 provides the board frontend (repoquery --whatprovides)
- [ ] 21.12. Acceptance of picture tests: upgrade run, two-board run, real compositor input instead of --steps · Extend the picture acceptance (07.12).
- [ ] 21.12. Acceptance picture for names · card shows the name; hidden shows "not shown", deleted shows "deleted person", a stopped person service shows "source unavailable", and the picker offers "choose me"
- [ ] 21.12. Acceptance test for the single-process tasks program · test fails if a child process or a module socket appears; compares pictures with the split build; manifest line fs:link = "*=linked,process"
- [ ] 21.12. Acceptance test with two sample services · One window reads planning and board sample services, writes to each, undoes in order, and keeps working when one service stops
- [ ] 21.12. Add-card title field opens without focus · The Add card title field opens without focus; typing does nothing until a second click
- [ ] 21.12. Adding a task fails in the window with "form-source-rejected" or "bad arguments" in version 0.0.16 · Blocker from the 07.12. acceptance: after an upgrade, log out and back in (probably the old service); with two boards, "+ Add card" is always rejected; fix in version 0.0.17.
- [ ] 21.12. Assignment share and units for planning · share applies to both slots, units applies to time only, calendar duration computed never stored
- [ ] 21.12. Backup in the tasks program (smallest step) · planning store goes to the Storage Box sub-account; commands "save now" and "check last backup" in the host; questions as question@1.0.0; CI runs a real check and restore plus a mutation test; screenshot needed
- [ ] 21.12. Blocked-by text as arrows and a blocked column · Waits-on text in a task becomes an arrow and a blocked column
- [ ] 21.12. Blocker: the fs-tasks gate lock is red on main (known since 23.11): seven crates use the old organisation URL and tags (fs-objects and fs-interfaces each with two sources); no single repin; fs-modules-planning takes over the core; no tag or release of fs-tasks from these crates until they are gone
- [ ] 21.12. Board axes and sample data on main, swimlanes still open · Board axes and --sample are on main (review yes, 07.12.); open: drawing swimlanes needs fs-forms and the starter (started)
- [ ] 21.12. Board filtering: a card shows on every board · with two boards, a new card appears on both because the board label is optional; the create dialog and planning 0.2.1 keyword are pending
- [ ] 21.12. Board form file is format 1 and the new forms crate rejects it · The board, list and day forms in the tasks repo must be moved to format 3; the workaround run is unchecked; the run-3 build shows an empty left sidebar, an orange "parts are locked" strip and the planning heartbeat reporting an old version
- [ ] 21.12. Board is only a view; properties stay with the object · Board columns can come from a workflow or a plain list; properties (priority, responsible) belong to the object; the workflow owns only transition rules
- [ ] 21.12. Board rename and delete in list and swimlane views · a question to answer before the tag: are board rename and delete blocked in the list and swimlane views (decision needed)
- [ ] 21.12. Board selection order · The first board selected is the first in name order, not the first or last created; a rule must be decided (decision needed)
- [ ] 21.12. Board sources from the board module · the task program reads board sources from the board module and sends edits to planning; quick-add waits
- [ ] 21.12. Break of the person-owner lookup in tasks · Moving to a per-program profile model breaks every user of the shared "me" lookup; a small breaking change per program
- [ ] 21.12. Card moved to Done keeps state needs-action · a finished card still has the open state
- [ ] 21.12. CHANGELOG 0.0.15 before the tag · The release notes must not state anything outdated; the delete sentence in the changelog must follow the starter change
- [ ] 21.12. Check values when writing tasks · Check colour and priority values when writing (validation in the core tasks crate).
- [ ] 21.12. Checklist and kanban and Gantt views in the program · the checklist with both percents, kanban and Gantt views in the forms of the program
- [ ] 21.12. Checklist view in tasks: simple list to tick off, no kanban needed
- [ ] 21.12. Choice labels for task state shown raw · the state value needs-action shows raw instead of a label
- [ ] 21.12. Claim and release commands for tasks · task.claim and task.release as commands; by taken from the person of the connection; bot or AI gets forbidden (help portal H1, must-rule 4); offline reservation as Offer; first claim is a receipt, second is a conflict
- [ ] 21.12. Classic board view: no dragging, grid block not built, shows "no tasks" although six records exist · The classic view is dishonest about its content; the grid block must be built and records shown
- [ ] 21.12. Clicks that do not work in the tasks window: no add column, no swimlanes or list view, Ctrl+N does nothing, no settings, "+ Add card" field has no focus, New task refuses typed visible column name, "Move to..." untested
- [ ] 21.12. Clippy warnings in tasks app · Three places: plan_view/cards.rs:88, source/rows.rs:25, source/sheet.rs:32 (map_unwrap_or)
- [ ] 21.12. Column field is free text, no choice list · the column is typed as an id that nothing shows (todo, doing, done, closed); "After card" and "Before card" are free text too; the choice list needs Writer::page
- [ ] 21.12. Column typed by its shown name is rejected · typing "In progress" instead of the id gives form-source-rejected
- [ ] 21.12. Columns source: scaffold planning pin not updated · the scaffold still pins planning 0.1.4 and does not match the new range
- [ ] 21.12. Combobox cut off at the right edge of the side column · Field and list are cut off at the right edge in the probe
- [ ] 21.12. Combobox suggest variant untested · The grey suggestion variant of the wrapper was not tested
- [ ] 21.12. Combobox wrapper missing in the product · All task descriptions use a plain select; typing does nothing; the wrapper works only in a changed probe description
- [ ] 21.12. Completion name may already exist · Check the interface crate before naming a task type Completion
- [ ] 21.12. Day form comment and README table are wrong · The day form comment says a task row gets fields from forms, which is false; the README table is stale; board and list pictures show example people from a fixed sample source; the test provider name must be the sample provider constant
- [ ] 21.12. Detail area shows "set" for empty fields and other tasks issues · Detail area shows "set" for empty fields; renaming a board pre-fills nothing; a note "style=office" stays after deleting the last board
- [ ] 21.12. Detail panel shows "set" for empty fields · Participants, priority, assignee, description and due show as set when they are empty
- [ ] 21.12. Due shows raw values and raw problem keys · Due is shown raw on cards and panel; a wrong time gives the raw key problem.not-a-number and a date without time gives problem.incomplete; a date-only due cannot be entered
- [ ] 21.12. Edit and delete of a task only by right-click · the side panel is read only, double-click does nothing, the Task menu says "Delete (coming soon)" and the Delete key does nothing; the description declares activate as task.edit
- [ ] 21.12. Effective cost calculator per cost object · a pure calculator computes planned values per slot and duration from work and units, used by bars and load view
- [ ] 21.12. Empty board placement descriptions fail the strict check · Descriptions place-unknown for empty, partial, rows and add, and place-takes side and bar fail the strict check today; separate card
- [ ] 21.12. Empty-state new-task button only with the real planning module · the sample data has no page permission, so the button shows only with real planning
- [ ] 21.12. Fewer random test runs in fs-tasks · Three random tests run 400 times by default; same reduction as in the planning brute-force fix
- [ ] 21.12. First BPMN import test on our workflow files · Use our own release workflow YAML files as the first BPMN import test
- [ ] 21.12. Flaky test and missing end-to-end test in tasks · The cause of a rare flaky test (a copy of the lock file descriptor on fork and exec; 7 of 160 parallel runs retried once, 0 of 250 serial) must be written into the test comment; an end-to-end test from task to introduce is missing (a mutant in the host survives) and goes to stage 4
- [ ] 21.12. Follow-up 1.3.0 tasks layouts · Re-link the tasks layouts to the new channels (dead bindings for progress, grouping and priority, plus the readme), and bind four frontends to the new channels; built on branches but not landed; the column limit without slot goes to a later card; the classic frontend binds six fields the service does not know, so a list goes to the attachment package. (started)
- [ ] 21.12. Forms README is stale after the bundle · Two lines in the forms README still say format 3 and an old binding rule; two very long comment lines in the form files
- [ ] 21.12. Fourth column "Closed" cut off at 1300 px · a horizontal scroll bar hides it
- [ ] 21.12. Frontend package not pulled by dnf · Installing fs-tasks from the channel does not pull the board frontend package; it must be installed by a separate command
- [ ] 21.12. fs-tasks 0.0.12 .desktop Exec line used fs-starter tasks (fixed in 0.0.14 and 0.0.16); user's machine not checked, which package version he has (decision needed)
- [ ] 21.12. fs-tasks-core: Board::move_card_shown and Boards.moveCard count the index like invoke (one meaning), plus a test "move down in the same column" (mutant x01 green); needed before tag 0.0.4
- [ ] 21.12. Gantt renderer inside the planning crate, pure, with a fixed output vocabulary (gantt.chart, gantt.row, gantt.bar, gantt.milestone, gantt.edge, gantt.unplaced, gantt.doubt) · the renderer builds the plan and returns a node tree; the component draws
- [ ] 21.12. Give every workflow all its states · Workflows must contain requested, waiting for decision, in review, paused, cancelled, done and archived states
- [ ] 21.12. Grid and table as forms of one tasks module; workflow view urgent · Decision of 29.11.: grid and table are two forms of the same module; the workflow view is needed soon so own work is visible
- [ ] 21.12. Healthy window shows a locked status line · status line always says "Locked: main; the rest works"
- [ ] 21.12. Honest board status · A task shows "in progress" only while an agent really works on it; a finished agent sets its own card to done with a note; a paused task is set back to open with a note; the coordinator checks the board on each round
- [ ] 21.12. Import of external issues as read-only tasks · Issues from a code host shown read-only beside the file tasks; open formats only, no writing in foreign repositories
- [ ] 21.12. Lane label shows a key · a lane head of a reference grouping must draw the referenced name, not the person id; planning lane type does not declare a target, the grouping channel decides
- [ ] 21.12. Lanes (assignee field) in the Gantt output · lane stays empty until step G7
- [ ] 21.12. Launcher /usr/bin/fs-tasks link missing in versions 0.0.16 to 0.0.18 · the release pin of the tasks package predates the commit that adds the link; fix is to pin the newer tool commit and release 0.0.19, then check the RPM listing
- [ ] 21.12. Linked stage 1 needs: board module not needed (components only), planning requires person; LS-7b drops; LS-8 link plan (started)
- [ ] 21.12. Lossy export limits per standard · JSON calendar tasks have no reason field (vendor property planned); iCalendar to-do has no failed or skipped state; skipped has no standard field
- [ ] 21.12. LS-8 F5: tasks window shows no person; detail panel says "set" on an empty card and click does nothing
- [ ] 21.12. LS-8 F8: fs-tasks blueprint gate not run for new key; no CHANGELOG line
- [ ] 21.12. M14: styles/*.tokens.json, CSS move or JSON exception (DTCG) · Not in the package until decided; the files are in the archive styles/ folder. (decision needed)
- [ ] 21.12. M8: host hint "service does not respond" (F-017) · Check whether it exists; otherwise host data plus form.
- [ ] 21.12. Not proven: window picture in headless run, upgrade from 0.0.12 to 0.0.16, real desktop start
- [ ] 21.12. Notes as appended history instead of overwriting
- [ ] 21.12. Notice after deleting the last board in swimlanes · The notice "1 of 1 could not be shown" with style office appears
- [ ] 21.12. One-process build: column titles and log lines still in German or unclear · Column titles "To do / In progress / Done" stay German when started; log lines "settings-not-started … no-link-way 501" and "watch module=planning form=rows unavailable" appear
- [ ] 21.12. Only board is declared as frontend; list, day and board-* stay in the program package, against the rule that the program package holds no frontend · own card
- [ ] 21.12. Open questions on the Gantt renderer · whether the schedule may run inside the renderer, one row per task versus flat bars, where the vocabulary is written once (data file or changelog), and whether the lane field is empty until G7 (decision needed)
- [ ] 21.12. Outcome registry with two percents · Outcomes (done, failed, cancelled, skipped) as objects with progress mapping and facts required; complete percent and ended percent shown together; cancelled, skipped and failed record why and where
- [ ] 21.12. Per-board card number · A fixed counter per board gives each card its number at creation, never taken from its position; no standard exists; last in order.
- [ ] 21.12. Person fields and field names in the tasks program · branch with words for field names, unreviewed, no CI; next program to bring ready
- [ ] 21.12. Pins in the -local and -testdata crates are newer than the archive tag · Newer pins and Domain API from fs-objects, fs-types and fs-people-directory sit in the archive tag; planning raises them itself.
- [ ] 21.12. Plan order of the tasks cut · Order: cut, then Markdown format and file target, git target, the views, access tags, BPMN module and workflow view, UML module last
- [ ] 21.12. Planning contract version range for tasks columns · planning contract range must be the catalog version, not crate version; tasks sets planning >=0.1.0,<0.2.0 now; planning 0.3.x bump held until pair person/planning 0.3.1 (decision needed)
- [ ] 21.12. Priority numbers and grouping for tasks · Tasks get a priority field from 0 to 9 (the JSCalendar priority scale) and categories, keywords and relatedTo for grouping; check the existing tasks_v2 work first; the priority is a guide, not a rule that forces strict order
- [ ] 21.12. Probe commits for program-no-code gate · Probe branch in fs-tasks and fs-people must show green when listed, and red when a .rs file is added; one clean data-only program probe is still missing
- [ ] 21.12. Progress bar per task from sub-tasks · A progress value per task from its sub-tasks, and one number for what is left to complete a repository
- [ ] 21.12. publish set for tasks 0.0.16 and person and planning · Publish set: person 0.3.1, planning 0.3.1, starter 0.0.13, tasks 0.0.16 and the frontend package; the publish plan read-only was written; person 0.2.1 must not be published
- [ ] 21.12. Quick-entry binding in the form: task.create and task.delete are already supplied by planning · Binding of the quick entry in the form still to be built
- [ ] 21.12. Rank for fracindex: no_std check and switch to fs-rank · The no_std build of fracindex is not checked; rank in fs-tasks-testdata (tasks_v1/rank.rs, without jitter) to switch to fs-rank
- [ ] 21.12. Reader of checklist files as first consumer · The wiki's generated repo pages reading open items from origin become the first consumer of the binding, not a second parser
- [ ] 21.12. README names planning 0.0.8 · The README still names the planning module version 0.0.8
- [ ] 21.12. Release fs-tasks fast but properly, through fs-forms and fs-scaffold · All paths of the release go through the forms and scaffold layers (18.11 release instruction)
- [ ] 21.12. Remove the duplicated task logic from fs-tasks and the planning module · The task core exists in fs-tasks and in fs-modules-planning; one copy must remain, the other uses it
- [ ] 21.12. Remove the _by field from items.rs:108 · Card for the owner of planning, from the help portal work (H1)
- [ ] 21.12. Rename board dialog does not prefill the name · The rename dialog's name field is empty
- [ ] 21.12. Repeat tasks from completion, with checklists · Recurring tasks repeat from the day they were completed; checklists are supported
- [ ] 21.12. Repository board view and tree for sub-tasks · Board of one repository, tree view for sub-tasks, add, edit, tick and move
- [ ] 21.12. Round 2 realtest findings for tasks · Findings: the Done column is cut off on the swimlanes frontend (fixed with the lanes work), the plain board is hardly different from the old board (see round 3 preparation), round 3 must run against the real planning service after the kanban and form steps.
- [ ] 21.12. Round 3 yes-or-no answers · Round 3 must answer each question yes or no in the run file: due date without offset, column label, and whether the binding limits real data.
- [ ] 21.12. Runner for program workflows does not exist yet · the runner is fs-tasks runner; the serverless workflow YAML format for the FS profile is open (fs-tasks forms README); workflow W1 can only run with it
- [ ] 21.12. Search in the tasks program · planning adapter on ObjectQuery (contains over title, description, keywords), catalog/search.toml, host search command with search field and results as rows; click opens the task; forms only, no code; screenshot needed
- [ ] 21.12. Seed data lacks priority and estimated values · Sample data is missing these fields
- [ ] 21.12. Separate frontend files for style, density, grouping and list (bug) · Plain, work-in-progress, swimlane, list and day frontends are separate files and should be variants or views of one frontend
- [ ] 21.12. Show workflow stations as swimlanes in fs-tasks · Every workflow station is one lane, cards show their state; the first lane holds open tasks, the last lane holds done, archived, paused and cancelled (more to discuss)
- [ ] 21.12. Status line reads "Locked: main; the rest works" · The status line shows this text on a healthy window
- [ ] 21.12. Stop waits for a service with its own Underway, decide at bundle review · A service that creates its own Underway is not waited for at stop; only the docs forbid it; decide at the bundle review (decision needed)
- [ ] 21.12. Swap owner to not-set-up-yet decorator · The tasks module owner line must move to the not-set-up-yet decorator, one swap per module
- [ ] 21.12. Tag fs-tasks v0.0.17 is a gate for the calendar chain and the planning RF steps · open
- [ ] 21.12. Task cost as two named slots, time and value · time slot always holds the time kind and is never overwritten; value slot takes a kind chosen from the registry; switching value kind refuses with the list of values that would be dropped
- [ ] 21.12. Task form field for weather dependency · The task form gets a "depends on weather" field picking from the shared condition set and shows the state badge
- [ ] 21.12. Task links to commit, branch, CI run and verdict · Done means the landing commit is named
- [ ] 21.12. Task list offers read and edit at window scope · description only, start in read mode
- [ ] 21.12. Task outcome name Outcome already exists · Use TaskOutcome for the task ends; the existing names are in texts, a module test fake and the starter (decision needed)
- [ ] 21.12. Task program declares the person module and the assignee field · the program description declares the person module and the assignee field on card and detail; the outdated comment saying cards do not show people in charge must be fixed
- [ ] 21.12. Task time zone not shown on card, detail or edit dialog · A task's own time zone is not visible on card, detail area or edit dialog; the comment in forms/board.toml says the opposite
- [ ] 21.12. Task view lines are never enabled (bug) · Four view lines and four view entries exist but no placement names them, so every view shows "coming soon"
- [ ] 21.12. task.edit and task.delete actions on rows · Part of crud-bind part 2 for the task board
- [ ] 21.12. task.edit without a change reference (undo only through changes and revert) · task.edit does not return a change reference, so undo works only through the change list and revert; compare-and-set answers 501
- [ ] 21.12. Tasks 0.0.14 accepts any planning version from 0.0.8 without upper bound
- [ ] 21.12. Tasks 0.0.16 names planning 0.3.1; acceptance against installed packages · not done
- [ ] 21.12. tasks 0.0.17 text commit before the tag · Calendars and the event module's needs follow tasks 0.0.17 in the channel; the tasks Known/Bekannt wording and AI note are a text commit before the tag
- [ ] 21.12. Tasks board window as the fourth switch path · Replace the tasks board window code (a fourth way to switch and delete) with the shared kanban element right after the board bundle, otherwise there are two boards.
- [ ] 21.12. Tasks checkout uses old pin branch · The tasks probe used an old branch with an action missing its at field, so the description did not open cleanly
- [ ] 21.12. Tasks columns source held until tag package 0.0.16 · fs-tasks tasks-columns-source-r2 fa3dcbb1 (later r3 907fd2d, main e83bda6a) must not land before starter tag and tag package 0.0.16
- [ ] 21.12. Tasks invisible after deleting the last board · the inference is that tasks stay stored but cannot be seen until a new board exists; not walked yet (decision needed)
- [ ] 21.12. Tasks lane cards · typed task references in the task plan (conditional), declare type in forms; a missing components file
- [ ] 21.12. Tasks lane objects for the board · the lane object and the lane commands (LN-1 landed as b9705fb9); add-lane, lane settings, and the lane factor for the time bars are open (started)
- [ ] 21.12. Tasks link waits for starter and planning releases · the tasks link (6a) waits for the next tag after 0.0.17, with planning and starter released first; the tasks version must not reject the new planning
- [ ] 21.12. Tasks one-frontend and starter minimum · tasks is board only with the views frontend; starter minimum 0.0.18 assumed (started)
- [ ] 21.12. Tasks program lacks the settings declaration file and its menu entry "Einstellungen" (step E3 and the acceptance E4 of the settings work) · The acceptance: menu, form, set a value, the value takes effect.
- [ ] 21.12. Tasks program with checklist lanes · Version 0.0.20; lanes, Gantt and timeline views in progress (started)
- [ ] 21.12. Tasks release 0.0.18 · the tasks program release waits for a green CI and a starter on forms 0.4.0 with tabs; the tasks branch stays a branch until its review rows are met
- [ ] 21.12. Tasks scaffold.toml names old version 0.0.8 · update it to the real state v0.1.5 and record the rule: JSCalendar keywords stay the standard field, tags only refer to them, no second list
- [ ] 21.12. Tasks settings file settings.json holds a value that belongs in the database (ADR 0100 item 13) · Move the value to the database.
- [ ] 21.12. Tasks Windows first target: installable and startable under Windows (unsigned, named so) · open
- [ ] 21.12. Tasks without own code: handcode files 274 to 0, then release
- [ ] 21.12. tasks-board-lane source not to land · Branch tasks-board-lane-source is not landed until the starter change lands (must-points 4 to 7)
- [ ] 21.12. TASKS-C K-a: caller templates pin by tag only, never by SHA · Drift compares bytes, so a SHA pin gives generated-changed; needs a new fs-release tag at or after 6798dba; or RELEASE_TAG may be a SHA (CI decision). (decision needed)
- [ ] 21.12. TASKS-C K-b: template writes blueprint warn, conflicts with planned block · Either the template writes block for data, or K2 drops block; drift runs twice (Linux warn, Windows hard). (decision needed)
- [ ] 21.12. TASKS-C K-d: emit/slot.rs no longer cleans categories · Line break in a category adds an extra line to the desktop file; add test and cleanup (the old RPM function did it).
- [ ] 21.12. TASKS-C K-e: tests/package_ci.rs:106 check pin count per file · Count of pins per file is checked too weakly (seen >= 1 for windows.yml).
- [ ] 21.12. TASKS-SRC acceptance and picture with real data (P6) · Acceptance with picture for tasks after the FormSource work; the tasks program shows real data under Linux through fs-starter.
- [ ] 21.12. Tasks: board.toml duplicated in fs-tasks and the board frontend (byte-equal) · one source only; the weak dependency (Recommends of the standard frontend) comes after
- [ ] 21.12. Templates for a new program's checklist · "New program idea" creates the repository's first checklist with standard sections
- [ ] 21.12. Testdata for tasks still points to the old organisation at tag v0.0.2 · Update the pointer.
- [ ] 21.12. text-object cards in the wrong checklist · Three text-object cards in the fs-tasks checklist change other repos; they move to the checklists of fs-kernel-forms (reader for text blocks), the words component owner and fs-tool-release, with a pointer line in fs-tasks
- [ ] 21.12. Time bars and load calculator read the lane factor · projected time in a lane equals item estimate times lane factor; calculators stay pure functions
- [ ] 21.12. Two lines for one subject: participants and assignee · both fields name the people in charge; decide whether they are one concept (decision needed)
- [ ] 21.12. Two or more boards: none selected, cards mixed · at start with two boards no board is chosen, all cards of all boards appear (once per board), and a new task fails with form-source-bad-arguments
- [ ] 21.12. Update in the tasks program (smallest step) · planning n goes to n+1 over PackageKit in a Fedora container; remote check U1; host restarts the module; read-only guard; negative test with a changed repomd.xml
- [ ] 21.12. Views over one task set · Checklist with percent, kanban, workflow, Gantt and UML views, one trait with one kind per view
- [ ] 21.12. Windows job for tasks: check the generated workflow file and attributes · fs-tasks gets windows.yml only from 0.0.22; check that its Windows job runs and that the attribute change (lost png and asc lines) harms nothing
- [ ] 21.12. Work packages for corrected decision: board recommended=true; release with pin lift; container test fresh install, upgrade from 0.0.16, weak-off (dnf upgrade of a newly added Recommends not yet proven)
- [ ] 21.12. Working-version notice at install · the install path and release notes must say that the release is a working version; card open
- [ ] 21.12. WP6 empty state: "New board" before "New task"
- [ ] 21.12. WP6 pin lift and CI release in the same commit (scripts/set-ci-release)
- [ ] 21.12. Wrong claim in the decision: Provides cannot come from covers, it comes from the program name · strike "from covers" in the decision text (code already right)
- [ ] 23.12. The task list over the module task (`forms/T1-task-list.toml`, frontend `tasks-list`, written) needs: the module served by the host and the starter (the module tag v0.1.1 exists), the natives of the module 0.2.0 (end, assign and set-progress come back in the form that requires it), steps (`checklist`) and dependencies (`tree`) in the detail, the board view over the module task instead of planning (`forms/board.toml` keeps reading planning until then).
- [ ] 23.12. View switch as a tabs frame · the two views (board, checklist) become two child places of one `tabs` frame in the form file, its `set = { from = "places", active = { setting = "program.tasks.start-view" } }` (cut ideas/CUT-view-switch-start-setting-2026-12-23.md); `from = "places"` is built by forms 0.22.0; the program waits for it, then replaces the table `[[view]]`
- [ ] 23.12. TC-2 Checklist VIEW in Tasks (cut ideas/CUT-tasks-views-settings-2026-12-23.md): second page `checklist` over the same rows, the tick wired to `task.end` (fs-module-task, built locally); waits for the tabs frame (TC-3) and the published task module
- [ ] 23.12. TC-3 View switch: see the card "View switch as a tabs frame" above (forms 0.22.0, C14)
- [ ] 23.12. TC-4 Two percents shown in the checklist view: the computed form `task-completion@1.0.0` lives in fs-module-task (card there); needs the sheet key for computed forms (C6)
- [ ] 23.12. TC-5 Markdown task-list format: owner C15, repository fs-format-markdown-tasks (card WR-7 there), pointer only
- [ ] 23.12. TC-6 to TC-8 (sync module over storage kinds, pilot of one repo's CHECKLIST.md as a binding, central board over all repos): lead repository is the future fs-module-sync (not created); pointer here; wait for the index chain; TV-3/TV-5/TV-6/TV-9 in ideas/CUT-tasks-views-sync.md
- [ ] 23.12. PIPE instead of a lane object (user decision Q87 yes, shape decided 23.12.; replaces all earlier texts of this card): the swimlane is NOT a lane object. A BASE PIPE object holds everything shared: limit, status, kind filter, items and the words put, take next and move. THREE KINDS extend the base and redefine NOTHING from it EXCEPT where they differ: the usual case is the order, i.e. the answer to "which is next" (queue: first in, first out; stack: last in, first out; bag: no order, next is empty and the view says so, not an error), but a kind may override any other part of the base (for example the limit rule or a word like put) if its behaviour is really different. Everything else comes from the base unchanged. A kind can be CONVERTED into another kind without moving its items, because the base data is the same. A later fourth kind, "ordered by a field" (any typed field, ascending or descending; covers priority and due date), is a new extension and needs no change to the base. Board columns ARE pipes; the swimlane is only a view layout over pipes. Replaces the Lane object of ideas/CUT-lane-object-color-2026-12-23.md (stored lane record, colour, rank, limit, cost fields, rollup, lane.delete in fs-module-planning, landed 5b663e13); the colour stays a primitive of the view layout, measures/rollup move to the pipe or the view (decide in the cut). Labels are text objects ("queue (first in, first out)", "stack (last in, first out)", "bag (no order, pick by hand)"). Each kind needs a kit row. Card only, work NOT started; next: an Opus cut (base fields, the three overrides, conversion rule, the move of the planning lane code, the sheet conversion with the board module owner C2), rows by pair 1; lead repository: the board module (fs-module-board), pointers here and in fs-module-planning

## Cards from the old central list (audit 23.12.2026; triage by the owner)

### Board, run, effort (5)
- [ ] Add a Checklist view to tasks: a simple list to tick off, without a Kanban.
- [ ] Keep task notes as an appended history instead of overwriting them.
- [ ] Fix fs-tasks not starting in containers (`host-notice-data-no-socket`) and the silent empty `dnf repoquery` without `-y`; decide if a plain install pulls in a frontend.

### Capture (08.12.)
- [ ] Check that the generated windows.yml Windows job of fs-tasks runs and that the .gitattributes change does not harm *.png or *.asc lines.

### Chain forms/scaffold (V0, 1)
- [ ] M5: Move seven named workflows and `kaskade-glied-fertig` to `fs-starter call planning`, then deploy fs-tasks on the agent machine.
- [ ] M7: Add `forms/next.toml` with the Today, Ready and Blocked views, based on the old next_view code; report missing attributes to the program owner.
- [ ] Create the six drift files with `fs-blueprint new` (gitattributes, windows.yml, packaging files, check.yml), commit them, then set blueprint to block.

### Checks before V1 (8b)
- [ ] W-1: Record the flaky-test measurement (7 of 160 parallel runs retried, 0 serial) in its comment; add an end-to-end test for tasks#k killing the host.rs mutant.
- [ ] Migrate fs-tasks forms board.toml, list.toml and day.toml from format 1 to format 3, which the new fs-forms requires.
- [ ] Update fs-tasks forms/README.md to format 3, fix the outdated binding sentence, and shorten two overlong comment lines in list.toml and board-swimlanes.toml.
- [ ] Fix fs-components draw_to_png: the first image of a process differs by 159 px from later ones; then remove the warm-up in fs-tasks picture.rs.
- [ ] Fix the fs-tasks day.toml comment and README strip-names table, and show the "sample data" label in the status line, which is cut off.
- [ ] Move fs-people-directory's pins to newer fs-types and fs-interfaces commits, then switch fs-tasks-testdata to fs-modules-person.

### Components (4)
- [ ] Build three more working board frontends beside `board`, each showing other data of the same module with its own style layer, switchable side by side.
- [ ] Land the fs-tasks layout update for 1.3.0 (dead bindings fixed, four frontends bound to new channels); it is built but not merged.
- [ ] Check values on write (color, priority) in the fs-tasks-core validate and check logic, as a follow-up to 1.3.0.
- [ ] Check whether jiff or calcard-next reads the RFC 8984 durations P1W2D and P1WT1H; if not, extend fs-types Duration::parse.
- [ ] Rename the workbench slot `panel` to `aside` and update the fs-tasks and fs-people layouts; define PANEL as the movable, detachable unit.
- [ ] Make the fourth board path, tasks/board.rs, its own card right after the board bundle to avoid two boards.
- [ ] Decide: the three round-3 questions in LAUF.md (due date without offset, column label, binding limits real data), yes or no.

### Converting every program (blueprint and forms, no own code)
- [ ] Ship tasks as the V1 pilot program.

### Inventory: objects instead of if (02.12.)
- [ ] Show the task's own timeZone on the card, the page field and the edit dialog, not only in the list column.
- [ ] Make the starter/forms Column field a proper Writer::page choice so column names are no longer rejected with form-source-rejected.
- [ ] Show Due as a formatted date, allow date-with-time input in tasks/forms, and remove the duplicated raw problem.* keys.
- [ ] Stop the tasks page field from showing "set" for empty fields.
- [ ] Prefill the "Rename board" field with the current board name.
- [ ] Fix the style=office hint shown after the last board is deleted.
- [ ] Keep one source for board.toml, since fs-tasks and fs-frontend-tasks-board hold identical copies, then add the weak dependency on the standard frontend.
- [ ] Complete the N2 acceptance check for v0.0.16, which provides fs-frontend-tasks-board, using repoquery --whatprovides.
- [ ] Make fs-tasks run as one process on Linux, with no child process and no second socket, through steps LS-1 to LS-8.
- [ ] Decide: how to handle a service with its own Underway::new(), which stop does not wait for (LS-2, documented only).
- [ ] Finish the fix so a newly created board is selected, since the host currently discards the new record ID in forms write.rs.

### Later / parked (9)
- [ ] End a worker session that has no commit or report line after a fixed time; workers then take their next task from a task list instead of chat.
- [ ] Use `tasks` with `*=linked` on Linux, with no child and no socket, as the acceptance proof for OM-3 at stage 1.

### Leftovers (11)
- [ ] Update the scaffold.toml planning entry from 0.0.8 to v0.1.5; record that JSCalendar `keywords` stay the only list and tags only refer to it.
- [ ] Add a minimal search to fs-tasks: planning adapter on ObjectQuery (title, description, keywords), a search command and field, and a result click opening the task.
- [ ] Add minimal backup to fs-tasks: planning store to a storage-box subaccount, back-up-now and check-last-backup commands, and a CI restic restore test.
- [ ] Test the fs-tasks update from fs-modules-planning n to n+1 via PackageKit in a Fedora container, with a negative probe on a manipulated repomd.xml.

### Leftovers of 16.12. (wind-down)
- [ ] TC-2: Build the tasks checklist view (TC-2) as a second page over the same rows, with tick wired to task.end once TC-1 and the tabs frame are done.
- [ ] CS-14: Add the tasks pane and the "make a task of this message" action (CS-14), after CS-9 is done.

### New programs (composed of modules)
- [ ] Make grid and table two forms of the same module in tasks, and build the workflow view urgently so one's own work is visible.

### Programs (6)
- [ ] Decide: whether the old "no dnf source" note is outdated, since rpm/stable now serves repomd.xml; if so, close KARTE-dnf-quelle.md.
- [ ] Add the tasks board menu (new, rename, delete), a filterable board dropdown, and an empty state for a new board before the first task.
- [ ] Remove all hand-written code from tasks (274 files to 0) and release the result.

### Rules and decisions of 27.11. (8a)
- [ ] Make the strict check pass on main for board, board-wip, day and list: fix slots side, bar, rows, add and main, and the day place-count.
- [ ] Acceptance: fs-tasks starts from the channel, and the click path is recorded with a date.

### Scaffold and blueprint (2)
- [ ] Unblock the fs-tasks publish: add a blocklist, bound planning's person dependency, tag starter v0.0.13 and tasks v0.0.16, and fix the signer doc and the release-signing reviewer.
- [ ] Move the real fs-tasks and fs-people blueprints off the struct form of `provides` that makes scaffold.toml unreadable, after fix-types is merged.
- [ ] Fix the existing blueprint findings in fs-tasks and fs-people: talk-not-found, file-unowned, code-in-program and layout-not-found for forms/list.toml.
- [ ] Finish the tasks code removal: delete -local and -testdata once fs-people is on fs-types v0.0.4, drop -cli from the contract, and move -app into forms/*.toml.
- [ ] Land tasks-columns (lanes to the columns slot) once the fs-settings decision is made; then set starter_min to the starter tag and review the delta.
